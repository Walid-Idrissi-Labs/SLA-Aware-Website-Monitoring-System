# Threat model

What the system protects, whom it trusts, what stops each threat today, and what would still be needed before strangers could rely on it. It describes the code on `main`. The [evidence ledger](evidence.md) says how each control is known to work, and the [decisions](decisions.md) say why it's built this way.

## Scope

SLA Monitor is a portfolio project: one AWS account (`us-east-1`), a few test accounts and two monitored endpoints. The stack is torn down between demos ([D-19](decisions.md#d-19)), and the public demo at `/demo` never calls AWS. Nothing here has been penetration-tested.

## What's worth protecting

- **Accounts and sessions:** Cognito accounts, and the ID token in the browser.
- **People's data:** endpoint names and URLs, notification addresses, check history, incidents and reports, in DynamoDB and the reports bucket.
- **The Monitor's position:** a function inside AWS that fetches URLs chosen by users, every minute.
- **The sender's reputation:** alert and report email goes out under the project's SES sender.
- **The bill:** Lambda, DynamoDB and API Gateway are paid per use.
- **Deploy credentials:** AWS credentials on the operator's machine, and the Terraform Cloud state, which holds the Google OAuth client secret.

## Who's involved

- **Visitors** load the app and the demo, call `GET /health`, and can sign up.
- **Signed-in users.** Sign-up is open, so this means anyone with an email address. A user can add up to ten endpoints (any public URL), choose where alerts go, and generate reports.
- **Monitored endpoints** are chosen by users and may be hostile: slow, huge, or redirecting.
- **Email recipients** are whoever a project's `notification_email` names.
- **The operator** holds the AWS, Terraform Cloud, Vercel and GitHub credentials.

## Boundaries

Each table gives the threat, what stops it today, how that's known, and what's left. "Known by" uses the ledger's terms: **Test** (a test in this repo), **Live** (seen on the deployed stack), **Once** (a one-off check, not in the repo) and **Code** (read from the code or configuration, never exercised).

### Browser and the app

The React app, built and served by Vercel ([D-05](decisions.md#d-05)).

| Threat | What stops it | Known by | What's left |
|---|---|---|---|
| Injected script steals a session | React escapes rendered text, and nothing in `frontend/src` sets raw HTML | Code | No Content Security Policy or other security headers: [`vercel.json`](../frontend/vercel.json) sets only caching. One injected script could read the ID token (valid for an hour) and, after a password sign-in, the 30-day refresh token the Cognito SDK caches in `localStorage`. An explicit log out clears both from the browser without revoking the refresh token, and an expired or rejected session clears only the ID token |
| A third party sees every visit | — | Code | `index.html` loads Google Fonts, so every visit sends a request to Google |
| A tampered build | Vercel builds what's on `main` | Code | Whoever can push to `main`, or change the Vercel project, controls the app. Branch protection wasn't assessed |

### Browser and Cognito

Sign-in, sign-up and password reset ([D-06](decisions.md#d-06), [D-07](decisions.md#d-07)).

| Threat | What stops it | Known by | What's left |
|---|---|---|---|
| Guessed or stolen passwords | At least 8 characters, with an uppercase letter, a number and a symbol. SRP, so the password itself never crosses the network | Code | MFA is off, and Cognito's threat protection add-on isn't enabled |
| A forged Google sign-in | The code flow with PKCE, and an OAuth `state` checked before the code is exchanged (PR #36) | Once: headless Chrome with Cognito intercepted, 2026-11-27, and Cognito's echo of `state` checked with a read-only call | A real Google round trip since the change hasn't been seen |
| Finding out who has an account | The reset page answers the same either way (PR #37) | Once | Cognito's own API says whether an address has an account (it answers `UserNotFoundException`), and sign-up reveals it anyway |
| Using up sign-up and reset email | — | AWS docs | Codes go through Cognito's default sender, which AWS [caps at 50 emails a day per account](https://docs.aws.amazon.com/cognito/latest/developerguide/quotas.html). Anyone can use them up, and sign-up and reset then stop for everyone until the cap resets |
| Bulk sign-ups | An email has to be verified before its first sign-in | Code | No CAPTCHA or bot protection, and each account can add ten endpoints |

### Browser and the API

API Gateway's HTTP API, and the API and Project Manager Lambdas behind it ([D-03](decisions.md#d-03)).

| Threat | What stops it | Known by | What's left |
|---|---|---|---|
| Calling the API without signing in | A JWT authorizer checks the token's signature, issuer, audience (the app client) and expiry on every route except `GET /health`. The Lambdas take the user id from the token's `sub` claim only | Code | `GET /health` is public and runs the API Lambda. Which Cognito token types the authorizer accepts wasn't tested |
| Reading or changing another user's endpoint | Every route with a project id loads the project and compares its owner with the caller (`get_project_or_403`, in both Lambdas); lists query the user index by the caller's id | Code | That one comparison is the only wall between users, who share every table. The tests stub it out rather than exercise it |
| Malformed or hostile input | The Project Manager checks every field it accepts: the URL rules ([D-15](decisions.md#d-15)), email syntax and length, threshold ranges, accepted-status syntax | Test for URLs and accepted statuses (`UrlValidationTest`, `AcceptedStatusValidationTest`); Code for the rest | — |
| Floods and runaway cost | API Gateway's account-level limits only | Code | No stage or route throttling is configured, and an HTTP API can't attach AWS WAF ([AWS docs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)). No function has reserved concurrency, so a flood on the API shares the account's Lambda concurrency with the Monitor (inferred). Each on-demand report is a synchronous invoke of up to 29 s, with no per-user limit, and a failed one returns up to 300 characters of the generator's error |
| Other sites acting for a signed-in user | No cookies: the token travels in a header | Code | CORS allows any origin, which is harmless without cookies |

### Monitor and the internet

The Monitor fetches user-chosen URLs every minute ([D-12](decisions.md#d-12), [D-15](decisions.md#d-15)).

| Threat | What stops it | Known by | What's left |
|---|---|---|---|
| Reaching internal addresses (SSRF) | Each host is resolved once, every address must be global unicast IPv4, and the connection goes to exactly those addresses. Every redirect hop is checked, at most three. Proxy settings from the environment are ignored | Test (`PublicAddressTest`: a server on 127.0.0.1 must never receive a connection). Once: 32 public sites gave the same results before and after, 2026-11-27 | "Global" is Python's `ipaddress` definition, and the tests cover the addresses they name |
| Saving a URL that points inside | Syntax rules when a URL is saved: http or https only, no credentials, a valid port, no IPv6 literal, no localhost, no non-public IPv4 literal in any spelling | Test (`UrlValidationTest`, from a case table the app's tests share). Once: a fuzz of about 6 million URLs (PR #48) | No DNS lookup at save time, so a hostname that resolves to a private address is accepted, and reads PRIVATE when checked |
| Learning how names resolve | — | Code | PRIVATE versus Down tells a user whether a name resolves to a non-public address. No connection is made, so it says nothing about what is behind it |
| Probing ports through the Monitor | — | Code | Any port is allowed, so a check is a once-a-minute "is this port open" signal against any public host: ten endpoints per account, and accounts are free |
| A hostile endpoint tying up the Monitor | At most 1 MiB is read, against one 10 s deadline per check. Probes still running at the cut-off are abandoned, and their endpoints skipped for that run | Test (`BoundedBodyTest`, `MonitorScanTest`) | The deadline is soft against a server that sends its headers a byte at a time: it can hold a worker past 10 s (inferred, not measured). Eight such endpoints could hold every worker for a whole run, leaving every endpoint queued behind them without a check |

### Lambdas and AWS

What each function may touch, and where data rests ([D-03](decisions.md#d-03)).

| Threat | What stops it | Known by | What's left |
|---|---|---|---|
| A compromised function reaching other data | One role per Lambda. DynamoDB and S3 grants name exact tables, the user index and the `reports/*` prefix ([`modules/iam`](../sla-monitor-terraform/modules/iam/main.tf)) | Code | `ses:SendEmail` is granted on `*` to the Monitor and the Report Generator, `ssm:GetParameter` on the `/sla-monitor/prod/*` path, and logging goes through the AWS-managed `AWSLambdaBasicExecutionRole`. Both API Lambdas can invoke the Report Generator, so the read-only API could still cause report writes and, with an empty event, the weekly email to every owner ([D-17](decisions.md#d-17)) |
| Data exposed or lost at rest | Buckets block all public access and are encrypted (SSE-S3) and versioned. Tables are encrypted by DynamoDB's default. Point-in-time recovery is on for four tables, and deletion protection for all five | Code | A teardown deletes everything, on purpose ([D-19](decisions.md#d-19)) |
| Leaked secrets | No secret in the Lambda code or the frontend bundle; the frontend's ids are public by design. The SES sender address is in SSM as a SecureString | Code | The Google OAuth client secret is a Terraform variable, so it is stored in the Terraform Cloud state |
| Personal data in logs | Log groups expire: 14 days for most Lambdas, 30 for the Report Generator, 7 for the API's access logs | Code | The Monitor logs every check with the endpoint's name and URL, and the access logs keep each caller's IP address |

### Email

Alerts and weekly reports through SES ([D-04](decisions.md#d-04)).

| Threat | What stops it | Known by | What's left |
|---|---|---|---|
| Mail to people who never asked for it | — | Code | `notification_email` takes any well-formed address and is never confirmed, on projects and in `PUT /me`. A user chooses the endpoint, its name and its URL, so they can have alerts sent to someone else under the project's sender. Nothing is delivered today only because SES had no verified sender and was in the sandbox on 2026-11-27: that's account state, not a control |
| Injected content in emails | User text is HTML-escaped in alerts and reports | Test for reports (`ReportDocumentTest`); Code for alerts | — |
| Spoofed or junked mail | — | — | No sender identity exists yet. A verified domain with DKIM would let the mail pass DMARC |

### Report downloads

Report files in the private reports bucket ([D-17](decisions.md#d-17)).

| Threat | What stops it | Known by | What's left |
|---|---|---|---|
| Downloading another user's report | The API checks ownership, then signs a link to that project's file only, valid for 5 minutes and served as a download | Code | Anyone who gets hold of the link within those 5 minutes can use it |

### Operator and deploys

| Threat | What stops it | Known by | What's left |
|---|---|---|---|
| A bad change reaching production | Every change goes through a pull request, and `terraform apply` is run by hand after reading the plan | — | Nothing enforces either: no CI runs the tests, and Vercel deploys every merge to `main` |
| A compromised dependency | Python libraries pinned to the Lambda layer's versions (`monitor/requirements.txt`), and an npm lockfile | Code | The layer is built by hand outside Terraform, and no dependency scanning runs |

## Accepted risks

| Risk | Why it's accepted | What would change that |
|---|---|---|
| A hostname that resolves to a private address can be saved | The check at connect time is the real gate, and a lookup at save time goes stale | Public sign-ups at scale |
| PRIVATE versus Down shows how a name resolves | Reading PRIVATE as down would send false DOWN alerts on a resolver glitch or split-horizon DNS | Evidence that the answer helps an attacker |
| Any port can be checked | Services on other ports are legitimate endpoints | Abuse reports |
| The 10 s deadline is soft against a server dripping its headers | A watchdog closing sockets from another thread would risk the run loop and lean further on `urllib3`'s internals. Today it costs one worker for one run | A real endpoint seen holding workers |
| Cognito says whether an address has an account | Sign-up reveals it anyway, so hiding it here closes nothing | Sign-up that hides it too |
| Endpoints reachable only over IPv6 can't be checked | It needs a VPC with IPv6 egress and a NAT gateway, about $32 a month ([D-01](decisions.md#d-01)) | A user who needs it |
| Reads stop at 1 MiB | The verdict comes from the status code, and reading more would reopen an unbounded read | — |

Accepted limits about correctness rather than security are in the [evidence ledger](evidence.md#accepted-limits).

## What public use would still require

In order:

1. **Confirmed recipients.** Send to a `notification_email` only after its owner follows a confirmation link, or limit it to the account's own verified address. Then SES production access with a verified domain and DKIM, and handling for bounces and complaints. This comes first: production access without it would let anyone send the project's mail to anyone.
2. **Rate limits:** stage throttling on the API, a per-user limit on report generation (an HTTP API has no per-client throttling, so it belongs in the app), and reserved concurrency for the Monitor.
3. **Bounded growth:** a cap on total projects per account, or a real delete; bot protection on sign-up; and a Monitor that fans out across invocations instead of eight threads in one.
4. **A policy for the Monitor:** ports limited to a short list, or proof that the user owns the endpoint; a per-target rate limit across accounts; and a contact address in the User-Agent.
5. **Browser hardening:** a Content Security Policy and security headers; tokens held in memory instead of `localStorage`; the refresh token revoked on logout; optional MFA.
6. **Cognito mail from the project's own SES sender**, which lifts the 50-a-day cap.
7. **A narrower invoke grant:** a rebuild-only entry point for the API, so it can't start the weekly job.
8. **Operations:** alarms on errors and skipped checks, a dead-letter queue for failed runs, CI for the tests, and a budget alarm.
9. **Account and data deletion**, and a privacy notice.

## Not assessed

- Penetration testing, and dependency vulnerability scanning.
- Account security on GitHub, Vercel and AWS: branch protection, two-factor sign-in, the root account, CloudTrail.
- Which Cognito token types the JWT authorizer accepts.
- HTML escaping beyond the report test and a read of the templates.
- The Monitor used as a source of load against third parties, beyond the per-account limit.
