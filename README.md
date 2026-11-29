# SLA-Aware Website Monitoring System

A serverless AWS platform that monitors HTTP endpoints, detects incidents from consecutive failures, computes SLA metrics (uptime, latency percentiles, MTTR, MTBF), and generates weekly reports. Infrastructure is fully managed via Terraform with remote state in Terraform Cloud.

**[Live demo](https://sla-aware-website-monitoring-system.vercel.app/demo)**: the full dashboard on sample data, running in your browser. No account needed; your changes stay in the browser and reset on reload.

---

## AWS Architecture

![Architecture](./assets/AWS_Architecture.png)

The system is event-driven and serverless. No persistent compute runs outside of Lambda invocations.

### Workflow

- **Monitoring** : EventBridge triggers the [Monitor Lambda](sla-monitor-terraform/lambda_src/monitor/handler.py) every minute. It scans the projects table for active targets, probes them in parallel (eight at a time, so a few slow sites cannot starve the rest), and writes results (status, latency, HTTP code) to the checks table. On status change (UP→DOWN or DOWN→UP), it sends an alert via SES.

- **Incident Detection** : EventBridge triggers the [SLA Processor Lambda](sla-monitor-terraform/lambda_src/sla_processor/handler.py) every hour. It reads recent checks and counts consecutive failures per project. When the count hits the project's configured threshold, it creates an incident record. On recovery, it closes the incident and records the duration.

- **Report Generation** : EventBridge triggers the [Report Generator Lambda](sla-monitor-terraform/lambda_src/report_generator/handler.py) every Monday at 08:00 UTC. It aggregates checks and incidents from the past week, computes the SLA metrics (uptime %, average and p95 latency, incident count, total downtime), evaluates them against per-project thresholds, assigns a severity, stores the report in DynamoDB, uploads JSON and HTML artifacts to S3, and emails the result via SES. The same Lambda also serves on-demand report generation (1/7/30-day windows) triggered from the dashboard, and rebuilds missing S3 artifacts when a download requests them. The HTML report is a self-contained, print-ready A4 document: Inter is embedded, so it renders the same everywhere, and a button opens the browser's Save as PDF, with page numbers and running headers (CSS page margin boxes, so Chrome and Edge 131+; other browsers print without them). Page one holds document control, a plain-language summary, the objectives with a three-way verdict (met, missed, or not proven when under 95% of the expected checks produced evidence, with a week-over-week comparison on weekly reports) and the error budget. The pages after it give per-day availability, response-time percentiles, failures by cause, the incidents (only their part inside the period counts), the evidence behind the figures, and the methodology and its limitations. Each report row keeps everything its document shows, so a rebuilt file matches the one first issued.

- **API & Dashboard** : API Gateway (HTTP API v2) fronts two Lambda functions. The [API Lambda](sla-monitor-terraform/lambda_src/api/handler.py) handles all read-only routes. The [Project Manager Lambda](sla-monitor-terraform/lambda_src/project_manager/handler.py) handles writes (users, projects). The frontend React SPA calls both through the same gateway.

- **Authentication** : Cognito User Pool with native email/password and Google OAuth 2.0. The login UI is a custom React page that talks to Cognito directly over SRP; Google sign-in goes through the Cognito OAuth endpoint with PKCE. API Gateway validates JWTs via its built-in authorizer before forwarding requests to either Lambda.

---

## Design Decisions

### Serverless

Since the workload is time-based and bursty :
  - **Once a minute** : is a burst of HTTP requests, and nothing else in between *(for the most part, most of the time)*.
  - **Once an hour** :  data scan.
  - **Once a week** :  heavier aggregation, but Lambda still makes more sense.

>Lambda is the best fit for this kind of workload, no idle cost. *and EventBridge handles scheduling at no additional charge*.

### DynamoDB

The access patterns are well-defined and do not require complex joins. The checks table writes at high frequency (one record per project per minute), so on-demand billing avoids provisioned capacity waste. TTL is set to 90 days on checks. Point-in-time recovery is enabled on configuration and report tables where data loss would be problematic.

The checks table uses a composite key (project ID partition, timestamp sort) for efficient time-range queries. The projects table has a GSI on user ID so the dashboard can list a user's projects without scanning the full table. Each project row also carries a per-day tally of its checks (up, down, no evidence), kept for 45 days and added to by the monitor on every check, so day-by-day history never has to read a month of raw checks.


### Why split the API across two Lambdas ?

The API Lambda only reads. It cannot write to any table or bucket, or send emails; its one other grant is invoking the Report Generator, to rebuild a missing report file. 
The Project Manager Lambda writes only users and projects, and invokes the Report Generator for on-demand reports. 

If the read path is compromised, the blast radius is limited (the [threat model](docs/threat-model.md#lambdas-and-aws) lists the exceptions). This separation also makes permissions explicit and auditable.

### Why Terraform Cloud

Remote state with locking and versioning, which eliminates the risk of state file corruption or merge conflicts.

---

## Data Layer : DynamoDB



| Table | Purpose | Key Design |
|-------|---------|------------|
| **users** | Profile data | Simple hash key (`user_id`) |
| **projects** | Monitoring targets (URL, thresholds, alerts) | Hash key (`project_id`) + GSI on `user_id` for user-scoped queries |
| **checks** | Raw HTTP check results | Composite key (`project_id` / `timestamp`) for time-range queries. TTL = 90 days |
| **incidents** | Failure episodes | Composite key (`project_id` / `start_time`) for chronological ordering |
| **reports** | Pre-computed weekly SLA aggregates | Composite key (`project_id` / `report_id`). Dashboard reads these instead of re-aggregating raw checks |

---

## Compute Layer : Lambda 

Each Lambda has a dedicated IAM role scoped to the exact tables and actions it needs. Following the principle of least privilege

| Function | Trigger | Responsibility [see diagram](./assets/AWS_Architecture.png) | IAM Scope |
|----------|---------|----------------|-----------|
| **Monitor** | EventBridge (1 min) | HTTP checks, write checks, alert on status change | Read projects, update projects (run claim, day tally, TLS cert), read/write checks, send SES, read SSM |
| **SLA Processor** | EventBridge (hourly) | Detect consecutive failures, create/close incidents | Read projects/checks, manage incidents |
| **Report Generator** | EventBridge (Mon 08:00 UTC) + invoked on demand and to rebuild | Aggregate metrics, evaluate thresholds, generate and email reports | Read projects/checks/incidents, read/write reports, write S3, send SES, read SSM |
| **API** | API Gateway | Read-only dashboard data | Read all tables (including GSI), read S3 reports, invoke Report Generator |
| **Project Manager** | API Gateway | User and project CRUD, on-demand reports | Read/write users and projects, query the user index (endpoint limit), invoke Report Generator |

---

## Security

- **IAM** : No shared roles. No wildcards on DynamoDB or S3. Each Lambda policy references exact table ARNs and S3 prefixes. The API Lambda has no write permission on any table or bucket.

- **Authentication** : Cognito handles registration, verification, password policies, and token issuance. Google OAuth is wired in as an IdP.

- **API Gateway** : JWT authorizer validates tokens against Cognito's JWKS before any request other than `GET /health` reaches a Lambda. The Lambda receives the authenticated user's identity in the request context.

- **Input handling** : The write path validates every field (URL scheme, email syntax, threshold ranges and types) and all user-controlled values are HTML-escaped before they are rendered into alert emails or the S3 HTML reports.

---

## Further reading

- [Architecture decisions](docs/decisions.md) : why each part is built the way it is, what else was considered, and when to revisit it.
- [Threat model](docs/threat-model.md) : the trust boundaries, what protects each one, the risks accepted, and what public use would still require.
- [Evidence ledger](docs/evidence.md) : what has been verified live, what only tests show, and what is estimated or unverified.

---

## Frontend

React 18 SPA built with Vite and Tailwind CSS. Deployed separately (Vercel).

Views:

- **Login / Signup / Confirm** : custom auth pages backed by Cognito SRP, plus "Continue with Google" via the Cognito OAuth endpoint (PKCE). The confirmation step is a six-tile one-time-code input.
- **Callback** : exchanges the OAuth authorization code for tokens
- **Dashboard** : a bento grid of KPI cards — system health with a minute-by-minute pass-rate area chart, mean latency with a bar chart, active incidents, and endpoint coverage — followed by one card per endpoint showing its latency trend, status strip and verdict. Auto-refreshes every minute.
- **Project Detail** : a single 1 h / 24 h / 72 h selector drives three panels — a per-check latency chart, an hourly heatmap laid out day × hour in UTC, with an Uptime tab (green → yellow → orange → red, grey where no check produced a verdict) and a Latency tab (each hour's median against the average-latency target, on a ramp with no red because slow is not down), and Vitals (uptime and evidence meters, a p50/p95 percentile chart, and the endpoint's status, HTTP code, accepted statuses, last check and certificate expiry). Below that: the incident state, Healthy → Suspect → Incident open → Recovering, derived from the last hour of checks by the same rules the backend uses and cross-checked against the incident record, which the hourly pass writes (the panel says when the record will catch up, and flags it if that time has passed); an incident report with a downtime-per-day trend, period-over-period deltas and reliability rows; the incident log; the SLA report table with on-demand generation and HTML/JSON downloads; and a hold-to-confirm delete zone.
- **Settings** : profile and notification email
- **Demo** (`/demo`) : the whole app on a hand-written dataset, with no account, API or Cognito. In demo mode [`api.ts`](frontend/src/lib/api.ts) hands every request to [`src/demo/handler.ts`](frontend/src/demo/handler.ts), which answers with the API's routes, response shapes, validation and error messages. Seven endpoint stories are anchored to the visit's hour, and their checks, incidents and reports are derived by the backend's own rules. Changes last until a reload, and every HTML report download is one sample rendered by the real report template ([`scripts/build-demo-report.py`](scripts/build-demo-report.py)).

An endpoint's verdict (Operational, Down, No evidence) comes from its latest check only while that check is fresh. With no check for 130 s it reads **Stale** instead of repeating the last verdict: one missed one-minute cycle is tolerated, two are not. An inactive endpoint reads **Not monitored** unless it left an incident open. Missing evidence never shows as up.

Keyboard: ⌘K (Ctrl K elsewhere, or the search chip in the header) opens a command palette to jump to any endpoint or page or add an endpoint; `?` lists the shortcuts; `j`/`k` move between the overview's endpoint cards and Enter opens one.

All charts are hand-rolled SVG — no chart library. API calls carry the Cognito ID token in the Authorization header; a 401 clears the session and returns the user to login.

The interface is dark-only by design — monitoring surfaces are read for long stretches, and the instrument aesthetic depends on it. Surfaces are opaque panels with hairline borders; there is no backdrop blur, no ambient animation and no WebGL, so an idle dashboard tab costs essentially nothing. Animation is limited to short, self-terminating transitions and is disabled under `prefers-reduced-motion`.

---

## Infrastructure as Code

Terraform code is under [`sla-monitor-terraform/`](sla-monitor-terraform/). State is managed in Terraform Cloud.

### Modules

- [`modules/dynamodb/`](sla-monitor-terraform/modules/dynamodb/) : Five tables with per-table TTL, GSI, and PITR configuration.
- [`modules/s3/`](sla-monitor-terraform/modules/s3/) : Reports bucket (lifecycle: Glacier after 365 days, noncurrent-version expiry after 90 days) and artifacts bucket (Lambda deployment packages, version expiry after 7 days).
- [`modules/iam/`](sla-monitor-terraform/modules/iam/) : Five roles with custom policy documents scoped to exact resource ARNs.
- [`modules/lambda/`](sla-monitor-terraform/modules/lambda/) : Reusable factory: archive source, upload to S3 keyed by content hash, create function and log group, attach invoke permissions. Immutable deployments — code changes produce new S3 objects and trigger updates.
- [`modules/apigateway/`](sla-monitor-terraform/modules/apigateway/) : HTTP API v2, JWT authorizer, routes, integrations, structured access logs.
- [`modules/cognito/`](sla-monitor-terraform/modules/cognito/) : User pool, Google IdP, app client, hosted UI customization.

The root [`main.tf`](sla-monitor-terraform/main.tf) wires modules together and defines EventBridge rules and cross-module permissions.


---

## Screenshots

Taken from the [demo](https://sla-aware-website-monitoring-system.vercel.app/demo), on its sample data.

#### Dashboard
![Dashboard](./assets/screenshot-dashboard.webp)

#### Project Details
![Project](./assets/screenshot-project.webp)

#### Weekly SLA Report
![Weekly SLA report](./assets/screenshot-report.webp)

---

## License

MIT — see [LICENSE](./LICENSE)
