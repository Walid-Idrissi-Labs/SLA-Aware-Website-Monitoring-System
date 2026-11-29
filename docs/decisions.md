# Architecture decisions

One record per decision: the problem, what was chosen, what else was considered, what it costs, and when to look at it again. Dates are when the decision reached the code. Work before November 2026 predates pull requests, so those records cite commits.

The original design is [PROJECT_SPEC.md](../PROJECT_SPEC.md). Where the built system departs from it, the record says so.

| # | Decision | Since |
|---|---|---|
| [D-01](#d-01) | Serverless, with no VPC | Original design |
| [D-02](#d-02) | DynamoDB on demand, with a 90-day TTL on checks | 2026-05-01 |
| [D-03](#d-03) | One Lambda and one role per job, with reads and writes split | 2026-05-01 |
| [D-04](#d-04) | Email straight from Lambda through SES, with no SNS | Original design |
| [D-05](#d-05) | The app on Vercel, not S3 and CloudFront | 2026-05-05 |
| [D-06](#d-06) | Our own sign-in pages, and Google through the code flow with PKCE | 2026-05-21 |
| [D-07](#d-07) | The same address with Google and a password gives two accounts | 2026-11-25 |
| [D-08](#d-08) | Three verdicts per check, and "not proven" when evidence is thin | 2026-11-16 |
| [D-09](#d-09) | Only the hourly SLA Processor writes incidents | Original design |
| [D-10](#d-10) | Deleting an endpoint only stops it | 2026-05-03 |
| [D-11](#d-11) | One DOWN per outage, and UP only after a DOWN | 2026-11-27 |
| [D-12](#d-12) | Parallel probes, evidence first, and time kept back for writes and alerts | 2026-11-25 |
| [D-13](#d-13) | A run claim against duplicate runs | 2026-11-27 |
| [D-14](#d-14) | Day tallies on the project row | 2026-11-25 |
| [D-15](#d-15) | The Monitor connects only to public addresses | 2026-11-27 |
| [D-16](#d-16) | Ten active endpoints per account | 2026-11-27 |
| [D-17](#d-17) | On-demand reports and downloads through the Report Generator | 2026-07-20 |
| [D-18](#d-18) | The app mirrors some backend rules, and the demo runs on them | 2026-11-26 |
| [D-19](#d-19) | Terraform Cloud, applies by hand, and a stack that comes down between demos | 2026-05-04 |

---

<a id="d-01"></a>
## D-01 · Serverless, with no VPC

**Since** the original design. `GET /health` on the API Lambda: `59ded0f`, 2026-05-21.

**Context.** The work comes in bursts: a round of HTTP checks every minute, a scan of recent checks every hour, a report every Monday. Nothing needs to run in between.

**Decision.** Lambda for all compute, EventBridge rules for the three schedules, and an API Gateway HTTP API in front of two Lambdas. No VPC.

**Alternatives.** An always-on server running a scheduler: it bills while idle and needs patching. Lambda inside a VPC: reaching the internet then needs a NAT gateway, about $32 a month. A REST API instead of an HTTP API: it costs more, and its extras (AWS WAF, usage plans, request validation, mock integrations) weren't needed. HTTP APIs have no mock integration, so the API Lambda answers `GET /health` itself.

**Consequences.** No idle compute cost. Checks leave from AWS's shared IPv4 ranges, so there is no fixed source address for a site to allowlist, endpoints reachable only over IPv6 can't be checked, and some sites challenge or refuse cloud addresses. With no network boundary around the Monitor, the guard against internal addresses has to live in code ([D-15](#d-15)).

**Revisit when** an endpoint needs a fixed source address, IPv6, or checks from more than one region.

**Code:** [`main.tf`](../sla-monitor-terraform/main.tf) (the EventBridge rules), [`modules/apigateway`](../sla-monitor-terraform/modules/apigateway/main.tf), [`modules/lambda`](../sla-monitor-terraform/modules/lambda/main.tf).

<a id="d-02"></a>
## D-02 · DynamoDB on demand, with a 90-day TTL on checks

**Since** 2026-05-01 · `3d3fb7a`; point-in-time recovery off for checks: `7988566`, 2026-05-05.

**Context.** Every read is by key: one project's checks over a time range, one user's projects, one project's incidents or reports. Writes are small and steady, one check per endpoint per minute, and nothing needs a join.

**Decision.** Five DynamoDB tables, billed on demand. Checks are keyed by project and timestamp (epoch milliseconds) and expire after 90 days through TTL. Incidents are keyed by project and start time (epoch seconds), reports by project and report id, and projects have a user index (`UserProjectsIndex`). Point-in-time recovery is on for users, projects, incidents and reports, and off for checks, which TTL turns over anyway. Every table has deletion protection.

**Alternatives.** RDS or Aurora: an always-on bill, and a VPC. Provisioned capacity: paying for throughput that sits unused at this load.

**Consequences.** Cost follows use. The three scheduled Lambdas Scan the whole projects table on every scheduled run and keep only what they need, so that read grows with every project ever created, deleted ones included ([D-10](#d-10)). Checks count time in milliseconds and incidents in seconds; mixing them up silently breaks range queries.

**Revisit when** the projects table reaches the thousands: an index on active projects would replace the Scan.

**Code:** [`modules/dynamodb`](../sla-monitor-terraform/modules/dynamodb/main.tf).

<a id="d-03"></a>
## D-03 · One Lambda and one role per job, with reads and writes split

**Since** 2026-05-01 · `3d3fb7a`.

**Context.** Five jobs with different triggers, timeouts and permissions: checking, recording incidents, building reports, serving the dashboard's reads, and taking its writes.

**Decision.** Five Lambdas, each with its own IAM role naming exact table ARNs: Monitor, SLA Processor, Report Generator, API (read routes) and Project Manager (write routes). Checks, incidents and reports each have a single writer: the Monitor, the SLA Processor and the Report Generator. Users are written only by the Project Manager. Projects have two writers: the Project Manager owns their configuration, and the Monitor updates its own bookkeeping on each row (the run claim, day tallies and the certificate cache).

**Alternatives.** One Lambda with a router: one role holding every permission. One Lambda per route: more to deploy, for the same roles.

**Consequences.** The API Lambda can't write a table or bucket, or send email. Two grants weaken that story: both API Lambdas can invoke the Report Generator ([D-17](#d-17)), which writes reports and files and, given an empty event, runs the weekly job; and `ses:SendEmail` is granted on `*`. A new job means a new Lambda, role and log group, and an update to these docs and the diagram.

**Revisit when** the invoke grant needs narrowing, or two jobs start needing the same permissions.

**Code:** [`modules/iam`](../sla-monitor-terraform/modules/iam/main.tf).

<a id="d-04"></a>
## D-04 · Email straight from Lambda through SES, with no SNS

**Since** the original design. Short client timeouts: PR #63, 2026-11-27.

**Context.** Every email goes to one project's owner: a DOWN or UP alert from the Monitor, or a weekly report from the Report Generator.

**Decision.** Both Lambdas call SES `SendEmail` with an HTML body. The sender address is read from SSM Parameter Store (`/sla-monitor/prod/ses/sender-email`) when an email is due, and the recipient is the project's `notification_email`. Since PR #63 the Monitor's SES and SSM clients give up quickly (1 s to connect, 2 s to read, two attempts), so a hung call can't use up the Monitor's run.

**Alternatives.** SNS: built to fan one message out to many subscribers, so one owner per message would mean a topic or subscription per user, and its email is plain text. A third-party email API: another vendor and another secret.

**Consequences.** Short and direct, but delivery depends on SES set-up the code can't do: a verified sender, ideally a domain with DKIM, and production access. On 2026-11-27 the account had no verified identity and SES was in the sandbox, so no email has been delivered yet ([evidence](evidence.md#pipeline)). A failed send is logged and not retried.

**Revisit when** SES is set up, and when bounces and complaints need handling.

**Code:** [`monitor/handler.py`](../sla-monitor-terraform/lambda_src/monitor/handler.py) (`send_email`, `ALERT_CONFIG`, `alert_on_transition`), [`report_generator/handler.py`](../sla-monitor-terraform/lambda_src/report_generator/handler.py) (`send_report_email`).

<a id="d-05"></a>
## D-05 · The app on Vercel, not S3 and CloudFront

**Since** 2026-05-05 · `b41e49b`; Cognito pointed at Vercel: `29f7fb8`, 2026-05-21.

**Context.** The original design served the React app from a private S3 bucket behind CloudFront.

**Decision.** Vercel hosts the app and builds it from GitHub on every merge to `main`. The dashboard bucket was removed, and Cognito's callback and logout URLs point at the Vercel domain. The browser calls API Gateway directly.

**Alternatives.** S3 and CloudFront as designed: a bucket, a distribution, origin access control and a deploy step to maintain. CloudFront would also have given the app and the API one domain, and a place for security headers and AWS WAF.

**Consequences.** Deploys need no AWS resources. The API is called from another origin, so CORS allows any origin; no cookies are used and the token travels in a header, so that doesn't let other sites act for a user. Security headers are Vercel's to set, and [`vercel.json`](../frontend/vercel.json) sets none ([threat model](threat-model.md#browser-and-the-app)). The API URL and the pool and client ids are baked into the bundle at build time; they are identifiers, not secrets. Google sign-in works only from the production domain, which is hard-coded as the callback.

**Revisit when** the app needs a custom domain, a Content Security Policy, or a WAF.

**Code:** [`frontend/vercel.json`](../frontend/vercel.json), [`main.tf`](../sla-monitor-terraform/main.tf) (`module "cognito"`).

<a id="d-06"></a>
## D-06 · Our own sign-in pages, and Google through the code flow with PKCE

**Since** 2026-05-21 · `4eb31d0`; the app's own pages: `c450cc9`, 2026-07-20; OAuth `state`: PR #36; password reset: PR #37.

**Context.** Sign-in first went through Cognito's hosted pages with the implicit grant, which hands tokens back in the URL fragment. Current OAuth guidance advises against that grant.

**Decision.** Google sign-in uses the authorization code flow with PKCE, and since PR #36 an OAuth `state` that is checked before the code is exchanged. Password sign-up, confirmation, sign-in and reset happen on the app's own pages, which talk to Cognito over SRP through `amazon-cognito-identity-js`. SRP proves the password without sending it.

**Alternatives.** Cognito's hosted pages: less code, but pages outside the app, and a redirect for password users too. AWS Amplify: a much larger library for the same calls.

**Consequences.** The app keeps the ID token in `localStorage` and uses it for its one-hour life. There is no silent refresh, so people sign in again after an hour. After a password sign-in the SDK also caches its own session in `localStorage`, refresh token included. An explicit log out clears it from the browser without revoking it, and an expired or rejected session leaves it in place ([threat model](threat-model.md#browser-and-the-app)). The Cognito domain still exists, because `/oauth2/authorize` and `/oauth2/token` live on it, so the hosted pages stay reachable.

**Revisit when** sessions need to outlast an hour, or tokens move out of `localStorage`.

**Code:** [`lib/auth.ts`](../frontend/src/lib/auth.ts) (`buildGoogleLoginUrl`), [`pages/Callback.tsx`](../frontend/src/pages/Callback.tsx), [`lib/cognito.ts`](../frontend/src/lib/cognito.ts), [`modules/cognito`](../sla-monitor-terraform/modules/cognito/main.tf).

<a id="d-07"></a>
## D-07 · The same address with Google and a password gives two accounts

**Since** 2026-11-25 · PRs #8, #10 and #11.

**Context.** Signing in with Google and signing up with a password on the same email creates two Cognito users, with two ids and two dashboards. Cognito can link them, but only before the Google identity first signs in, which in practice means a pre-sign-up Lambda trigger.

**Decision.** Keep them as two separate accounts that both work. The email is the pool's username attribute, not an alias, and it stays mutable: an identity-provider mapping into an immutable attribute only succeeds on the sign-in that creates the user (PR #8). The Google button says the accounts are separate (PR #36).

**Alternatives.** A linking Lambda: a sixth function, which can link only password-first accounts (a Google-first one would have to be refused), and which needs a retry in the callback for Cognito's "already found an entry" error. Email as an alias: tried on 2026-11-16 (`4bac5e7`). Only the last account to verify an address can sign in with it, so the two accounts could lock each other out; PR #11 reverted it.

**Consequences.** No extra Lambda, and both sign-in methods keep working. Someone who uses both methods has two dashboards, each with its own endpoints. The pool's schema and sign-in settings can't be changed in place: any change to them replaces the pool and deletes every account.

**Revisit when** people ask for one account across both methods.

**Code:** [`modules/cognito`](../sla-monitor-terraform/modules/cognito/main.tf).

<a id="d-08"></a>
## D-08 · Three verdicts per check, and "not proven" when evidence is thin

**Since** 2026-11-16 · `0de530e`; the report's verdict: PR #29; no figures without evidence in the app: PRs #54 and #59.

**Context.** A check can fail because the site is down, or because the Monitor didn't get a fair answer: a bot challenge, or an address it refuses to connect to. Counting those as down sends false alerts, and counting them as up hides outages. A report built on a few hours of checks can't prove a week of uptime either.

**Decision.** Each check is a success, a failure, or inconclusive. Accepted status codes are set per endpoint (200–399 by default) and tested first. Otherwise a bot challenge (a `cf-mitigated` or `x-amzn-waf-action` header) or a refused address ([D-15](#d-15)) is inconclusive. Anything else is a failure, including timeouts and DNS, connection or TLS errors, which are evidence about the site. Uptime is counted over conclusive checks only. A report's objective is met, missed, or not proven when under 95% of the expected checks produced a verdict (`SLO_MIN_COVERAGE_PCT`). Each check stores the accepted statuses it was judged by, so editing them later doesn't rewrite history.

**Alternatives.** Up only on HTTP 200, as the first version judged it. Uptime over every expected check, which charges the site for the Monitor's gaps.

**Consequences.** The app, the reports and the alert rule all carry the third state, and an evidence percentage sits beside every uptime figure. A report with no conclusive check shows "—" for uptime, not 0% (PR #59). An inconclusive check breaks a failure run, so a blocked probe can't cause a DOWN alert.

**Revisit when** real reports show the 95% bar is too strict or too loose.

**Code:** [`monitor/handler.py`](../sla-monitor-terraform/lambda_src/monitor/handler.py) (`classify_response`, `is_bot_challenge`, `write_check`), [`report_generator/handler.py`](../sla-monitor-terraform/lambda_src/report_generator/handler.py) (`compute_availability_metrics`, `evaluate_sla`), [`lib/format.ts`](../frontend/src/lib/format.ts).

<a id="d-09"></a>
## D-09 · Only the hourly SLA Processor writes incidents

**Since** the original design. Two-hour window: PR #26, 2026-11-26.

**Context.** The Monitor sees one check at a time and has 30 seconds per run. An incident record needs the whole run of failures: when it started and when it ended.

**Decision.** Only the SLA Processor writes incidents. Every hour it reads the last two hours of checks, opens an incident for each run of at least N failures that isn't already on record (`run_on_record`, then a conditional put), and closes it at the first success. It reads two hours, not one, so an outage that crosses the hour mark is seen whole (PR #26). The Monitor applies the same N-failures rule to alerts, but never writes incidents.

**Alternatives.** The Monitor writes incidents as it alerts: two writers for one table, inside a run that has 30 seconds for every endpoint.

**Consequences.** An alert can come up to an hour before its incident is on record. The endpoint page shows that gap and says when the next pass will close it (PR #27). Two missed passes in a row can lose or shorten an outage ([accepted limits](evidence.md#accepted-limits)).

**Revisit when** incidents must be on record within minutes.

**Code:** [`sla_processor/handler.py`](../sla-monitor-terraform/lambda_src/sla_processor/handler.py) (`process_project`, `find_failure_runs`, `run_on_record`, `open_incident`, `close_incident`).

<a id="d-10"></a>
## D-10 · Deleting an endpoint only stops it

**Since** 2026-05-03 · `50aaa2c`; closing incidents left open: PR #20, 2026-11-25.

**Context.** Past reports and incidents still matter after an endpoint is removed.

**Decision.** Delete sets `active` to false. The project row and its incidents and reports stay, and its checks expire through TTL after 90 days. Every hour the SLA Processor also visits inactive projects, and closes an incident left open when monitoring stopped, at the last check, marked `monitoring_stopped`. MTTR leaves those cut-off incidents out; downtime keeps them.

**Alternatives.** A hard delete: report history lost, and a cascade across four tables.

**Consequences.** Deleted projects never leave the projects table, so the per-minute Scan reads them and the hourly pass queries them forever; a note in the code puts the limit at about a thousand. There is no way to delete an account or its data.

**Revisit when** inactive rows reach the hundreds, or someone asks for their data to be deleted.

**Code:** [`project_manager/handler.py`](../sla-monitor-terraform/lambda_src/project_manager/handler.py) (`handle_delete_projects_id`), [`sla_processor/handler.py`](../sla-monitor-terraform/lambda_src/sla_processor/handler.py) (`settle_inactive_project`).

<a id="d-11"></a>
## D-11 · One DOWN per outage, and UP only after a DOWN

**Since** 2026-11-27 · PR #64.

**Context.** A blocked check in the middle of an outage (failures, one inconclusive check, more failures) used to send a second DOWN, and a short flap could send an UP with no DOWN before it.

**Decision.** DOWN fires when the last N checks all failed and no run of N failures has completed since the last success. UP fires on the first success after such a run. Both rules use `_alerted_before`, which walks back over the 2N+5 most recent checks. If those run out before the outage's start, it counts the failures it can see, and prefers a duplicate email to a missed one.

**Alternatives.** Alert state stored on the project row: a new write path, and state that can drift from the checks. Comparing with the previous check only: an alert on every flap.

**Consequences.** No state beyond the checks themselves. A long outage broken up by many inconclusive checks can outrun the lookback and send a second DOWN. Alert decisions aren't stored: only the logs show them, for 14 days.

**Revisit when** alert history needs to be shown or audited.

**Code:** [`monitor/handler.py`](../sla-monitor-terraform/lambda_src/monitor/handler.py) (`detect_transition`, `_alerted_before`, `fetch_recent_checks`).

<a id="d-12"></a>
## D-12 · Parallel probes, evidence first, and time kept back for writes and alerts

**Since** 2026-11-25 · PR #19; alert reserve: PR #63.

**Context.** The Monitor has 30 seconds per run. Probed one after another, a few endpoints timing out at 10 seconds would starve every endpoint after them.

**Decision.** Up to 8 probes run in parallel threads, and every AWS call stays on the main thread. Probing stops with 12 seconds left: unfinished probes are abandoned, and their endpoints get no check that run (they read Stale, not Down). Every finished check is written before any alert is considered, and no alert starts with less than 8 seconds left. The order is shuffled each run, so no endpoint is always last.

**Alternatives.** One invocation per endpoint, fanned out through a queue: a new service. `asyncio`: a rewrite of the HTTP stack the address guard plugs into ([D-15](#d-15)). More threads: a 256 MB Lambda has a fraction of a vCPU, and more handshakes at once would inflate the latencies being measured.

**Consequences.** A slow email can't cost a check. About eight endpoints that time out fill the probe window; past that, some endpoints are skipped each run, at random ([threat model](threat-model.md#monitor-and-the-internet)).

**Revisit when** active endpoints reach the low hundreds, or the logs show "Out of time — skipped".

**Code:** [`monitor/handler.py`](../sla-monitor-terraform/lambda_src/monitor/handler.py) (`lambda_handler`, `CHECK_WORKERS`, `WRITE_RESERVE_SECONDS`, `ALERT_RESERVE_SECONDS`).

<a id="d-13"></a>
## D-13 · A run claim against duplicate runs

**Since** 2026-11-27 · PR #42.

**Context.** EventBridge delivers at least once, and Lambda retries a failed asynchronous invoke, so two runs can check the same minute. A second row in a minute skews uptime and the alert window.

**Decision.** Before writing a check, the Monitor claims the minute on the project row: `last_run_at` is set to this run's start only if the previous claim is more than 30 seconds older, or belongs to this same run (for the SDK's own retry). If the claim fails, another run has already stored this minute, so this one stores nothing and alerts on nothing. The claim rides on the day-tally update the Monitor already makes ([D-14](#d-14)).

**Alternatives.** Turning off the async retries: that doesn't stop duplicate deliveries. A transaction over the claim and the check: a failed tally would then cost the check, and evidence comes first. A dedupe key on the checks table: its sort key is the probe's own timestamp, which differs between runs.

**Consequences.** No extra write. A duplicate more than 30 seconds after the first still stores: at worst two genuine checks in a minute, never a false one. The claim and the write aren't atomic, so a failed write leaves the minute claimed and the tally one high ([accepted limits](evidence.md#accepted-limits)).

**Revisit when** the schedule changes from one minute (`MIN_RUN_GAP_MS` assumes it).

**Code:** [`monitor/handler.py`](../sla-monitor-terraform/lambda_src/monitor/handler.py) (`claim_and_count`, `MIN_RUN_GAP_MS`).

<a id="d-14"></a>
## D-14 · Day tallies on the project row

**Since** 2026-11-25 · PR #21.

**Context.** The day strips show 14 days on the dashboard and 30 on the endpoint page. Building them from raw checks means reading up to 43,200 rows per endpoint for a month.

**Decision.** After each check, the Monitor adds one to that day's counter on the project row (`d<YYYYMMDD>_up`, `_down` or `_inconclusive`) and drops counters older than 45 days. The API turns them into days, with each day's outage seconds taken from incidents.

**Alternatives.** Daily rows in the checks table: its sort key is a numeric timestamp, so a day row would need a made-up one. A new table: another resource and more IAM. Counting at read time: the 43,200 rows above.

**Consequences.** No IAM change, since the Monitor already updated project rows. History starts on the day counting began, and earlier days show as untracked. The counters are stripped from the project in API responses.

**Revisit when** history past 45 days is needed.

**Code:** [`monitor/handler.py`](../sla-monitor-terraform/lambda_src/monitor/handler.py) (`claim_and_count`, `DAILY_KEEP_DAYS`), [`api/handler.py`](../sla-monitor-terraform/lambda_src/api/handler.py) (`_daily`).

<a id="d-15"></a>
## D-15 · The Monitor connects only to public addresses

**Since** 2026-11-27 · PRs #45, #46, #47, #48 and #49.

**Context.** Every minute, from inside AWS, the Monitor fetches URLs that any signed-in user typed. Unchecked, it could be pointed at addresses inside its own environment (loopback, link-local, private ranges), or at an answer big enough to exhaust it. Checking the URL when it's saved isn't enough: DNS can change afterwards, and every redirect names a new host.

**Decision.** At connect time the Monitor resolves the host once (IPv4), refuses unless every address is global unicast by Python's `ipaddress` rules, and connects to exactly those addresses, so DNS can't change between the check and the connection. TLS still verifies the hostname. Redirects are followed by hand, at most three, and each hop goes through the same check. At most 1 MiB is read, against one 10-second deadline for the whole check. Proxy settings from the environment are ignored. A refused address makes the check inconclusive with the cause `private` (PRIVATE in the app), not a failure. When a URL is saved it gets a syntax check only, with no DNS lookup: http or https, no credentials, a valid port, no IPv6 literal, no localhost, and no non-public IPv4 literal in any spelling. The `requests` and `urllib3` versions the guard depends on are pinned (PR #49).

**Alternatives.** Resolving only when the URL is saved: DNS can change later. Refusing redirects: a redirect to a dead site would read as up. Network egress rules: they need a VPC and a NAT gateway ([D-01](#d-01)). Treating PRIVATE as down: a resolver glitch or split-horizon DNS would send false DOWN alerts.

**Consequences.** The guard plugs into `urllib3` as a connection class, so a library upgrade needs the tests re-run on the new versions. A hostname that resolves to a private address can be saved, and reads PRIVATE. Any port is allowed. The deadline is soft against a server that drips its headers ([threat model](threat-model.md#monitor-and-the-internet)).

**Revisit when** the `requests` layer is upgraded, or IPv6 endpoints are needed.

**Code:** [`monitor/handler.py`](../sla-monitor-terraform/lambda_src/monitor/handler.py) (`is_public`, `connect_public`, `fetch`, `drain`, `perform_http_check`), [`project_manager/handler.py`](../sla-monitor-terraform/lambda_src/project_manager/handler.py) (`url_problem`), [`tests/url_cases.json`](../sla-monitor-terraform/lambda_src/tests/url_cases.json).

<a id="d-16"></a>
## D-16 · Ten active endpoints per account

**Since** 2026-11-27 · PRs #43 and #44.

**Context.** Sign-up is open, and every endpoint costs a probe a minute and a share of the Monitor's eight workers.

**Decision.** Creating a project, or reactivating one through an edit, first counts the user's active projects on the user index and answers 409 at ten. The Project Manager's role gained one read-only grant: Query on that index only. At the limit, the add dialog explains it instead of offering the form (PR #44).

**Alternatives.** An atomic per-user counter: new state that can drift. No limit.

**Consequences.** Count-then-write isn't atomic and the index is eventually consistent, so simultaneous creates can overshoot by one or two. The count reads every project the user ever made, deleted ones included. The limit is per account, and accounts are free.

**Revisit when** abuse appears, or the limit should depend on a plan.

**Code:** [`project_manager/handler.py`](../sla-monitor-terraform/lambda_src/project_manager/handler.py) (`at_project_limit`, `MAX_ACTIVE_PROJECTS`), [`lib/format.ts`](../frontend/src/lib/format.ts) (`MAX_ACTIVE_PROJECTS`).

<a id="d-17"></a>
## D-17 · On-demand reports and downloads through the Report Generator

**Since** 2026-07-20 · `8d6c13d`; synchronous invoke and self-healing downloads: `8dc3422`, 2026-07-21; the API's bucket listing grant: `b1cc15a`, 2026-07-22.

**Context.** Weekly reports run on Mondays, but people also want one for the last 1, 7 or 30 days, and report files live in a private bucket.

**Decision.** One Report Generator with three modes. An empty event runs the weekly job and emails each owner (EventBridge). `{project_id, days}` builds an on-demand report with no email: the Project Manager invokes it and waits, with a 29-second timeout to stay under API Gateway's 30. `{project_id, report_id}` rebuilds a missing file from the stored report row: the API invokes it when a download finds no file. A download is a presigned S3 link valid for 5 minutes, issued after the ownership check, for a file under that project's prefix.

**Alternatives.** An asynchronous invoke: its failures went unseen, which is why `8dc3422` made it synchronous. A public bucket, or files streamed through the API: no access control, or Lambda's 6 MB response limit.

**Consequences.** Failures reach the person who asked. Both API Lambdas hold `lambda:InvokeFunction` on the Report Generator, so either could start the weekly job, though the code only ever sends the two shapes above. On-demand generation has no per-user rate limit. An on-demand report's id is its window and its day, so a repeat request overwrites the file rather than adding one.

**Revisit when** a 30-day report gets close to 25 seconds, or the invoke grant needs narrowing.

**Code:** [`report_generator/handler.py`](../sla-monitor-terraform/lambda_src/report_generator/handler.py) (`lambda_handler`, `_run_on_demand`, `_run_rebuild`), [`project_manager/handler.py`](../sla-monitor-terraform/lambda_src/project_manager/handler.py) (`handle_generate_report`), [`api/handler.py`](../sla-monitor-terraform/lambda_src/api/handler.py) (`handle_report_download`, `_rebuild_report_artifact`).

<a id="d-18"></a>
## D-18 · The app mirrors some backend rules, and the demo runs on them

**Since** 2026-11-26 · PRs #30 to #32 (the demo); #34 (the About page's sandbox).

**Context.** The app explains its verdicts as they happen (incident state, coverage, pipeline events), and the demo has to behave like the real thing with no AWS account behind it.

**Decision.** A few backend rules have TypeScript copies ([`lib/format.ts`](../frontend/src/lib/format.ts), [`lib/pipeline.ts`](../frontend/src/lib/pipeline.ts), [`about/sandbox.ts`](../frontend/src/about/sandbox.ts)). In demo mode (`/demo`) every API call is answered in the browser, from a hand-written dataset run through those rules ([`demo/handler.ts`](../frontend/src/demo/handler.ts)), and nothing reaches AWS. Tests tie the copies together where they can: one table of URL cases drives both the Python and the TypeScript validators, and a test reads the endpoint limit out of the Python handler.

**Alternatives.** A shared rules package: Python and TypeScript don't share code cheaply. A demo backed by a real stack: a running bill, and a public target.

**Consequences.** Two copies of each mirrored rule, so a backend change has to update its copy. The incident rules were fuzzed against the Python processor once (400 of 400 sequences matched, PR #34), but there is no standing parity test.

**Revisit when** the mirrored rules start changing often, or a copy is found to drift.

**Code:** [`frontend/src/demo/`](../frontend/src/demo/), [`frontend/tests/demo.test.mjs`](../frontend/tests/demo.test.mjs).

<a id="d-19"></a>
## D-19 · Terraform Cloud, applies by hand, and a stack that comes down between demos

**Since** 2026-05-04 · `8e4a0e0`; teardown scripts: `175177f`, 2026-08-05.

**Context.** One person deploys a portfolio stack that bills a little for every minute it runs.

**Decision.** Terraform keeps its state in Terraform Cloud, and applies are run by hand; there is no CI or CD. [`scripts/demo-up.sh`](../scripts/demo-up.sh) brings the stack up and points the Vercel build at it. [`scripts/demo-down.sh`](../scripts/demo-down.sh) turns off the tables' deletion protection and destroys everything.

**Alternatives.** An S3 state bucket with a DynamoDB lock table: two resources to create by hand before Terraform can run. Applies from CI: AWS credentials in CI, and a pipeline to maintain. Leaving the stack up: a small, steady bill.

**Consequences.** Nothing bills while the stack is down. A teardown deletes every check, incident, report, project and account, so history restarts at each bring-up, and the frontend-only demo is what's always online. The `requests` Lambda layer is built by hand outside Terraform, with its versions pinned in [`monitor/requirements.txt`](../sla-monitor-terraform/lambda_src/monitor/requirements.txt). The tests are run by hand before each pull request.

**Revisit when** the stack has users whose data has to survive.

**Code:** [`main.tf`](../sla-monitor-terraform/main.tf) (the `cloud` block), [`scripts/demo-up.sh`](../scripts/demo-up.sh), [`scripts/demo-down.sh`](../scripts/demo-down.sh).
