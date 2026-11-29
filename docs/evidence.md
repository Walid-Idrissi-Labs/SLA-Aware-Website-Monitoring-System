# Evidence ledger

What has been shown to work, how and when, kept apart from what is only built, estimated or claimed. A claim that isn't here hasn't been checked.

> The live stack was last seen up on 2026-11-27 and was down by 2026-11-28. It is torn down between demos ([D-19](decisions.md#d-19)), so the live rows below can't be re-run today. Both test suites were re-run on `main` at `ab1738e` on 2026-11-29: 111 backend tests and 92 frontend tests, all passing.

| Status | Meaning |
|---|---|
| **Live** | Seen on the deployed stack, on the date given |
| **Test** | A test in this repo shows it, and anyone can re-run it |
| **Once** | Shown by a one-off experiment that isn't in the repo |
| **Code** | Follows from the code or configuration, never exercised |
| **Estimate** | A number worked out, not measured |
| **Unverified** | Built or claimed, never checked |

The backend tests are in [`lambda_src/tests/test_verdicts.py`](../sla-monitor-terraform/lambda_src/tests/test_verdicts.py), and the frontend's run with `npm test` in `frontend/`.

## Pipeline

| Claim | Status | Evidence | Caveat |
|---|---|---|---|
| A check lands every minute for each active endpoint | Live | 2026-11-25 to 11-27: after every apply that changed the Monitor, both endpoints kept getting one check a minute. On 11-27 the spacing was 59–61 s, for example 41 checks in the 41 minutes after the 18:01 UTC apply | Two endpoints |
| Slow endpoints can't starve the rest | Test, Once | `MonitorScanTest`. PR #19, on real sockets: 9 timeouts, 2 fast answers and a 503, all written in 6.0 s | The real-socket run was local, not on Lambda |
| Every check row records when its run, probe and write started | Live | 2026-11-27, after the PR #40 apply: every new row carried the three times in order. Runs started about 48.9 s into the minute, with start-up 8–27 ms and probes 160–210 ms | — |
| A duplicate run stores no second check | Test, Live | `DuplicateRunTest`. 2026-11-27: no "Claimed by another run" line in normal running, as expected | A real duplicate delivery has never been seen |
| Day tallies count every check | Live | 2026-11-25, after the 22:36 UTC apply: both rows counting from that day, no rollup warnings, and the API serving 14 days on the list and 30 on the endpoint | — |
| The hourly pass records an outage once, even across the hour | Test, Live | `HourBoundaryTest`, `OpenIncidentWindowTest`. The 14:00 UTC pass on 2026-11-26 ran clean on 120 checks | No incident has been opened or closed live: the live data never had one |
| An incident left open on a deleted endpoint gets closed | Test | `InactiveIncidentTest` | Never needed live |
| DOWN fires once per outage, and UP only after a DOWN | Test | `TransitionTest` | Never triggered live, since no outage happened |
| An alert can't run the Monitor out of time | Test, Estimate | `AlertBudgetTest`, `MonitorScanTest`. A hung SES or SSM call ends within about 7 s: two attempts of 1 s to connect and 2 s to read | — |
| Alert and report emails reach their recipient | Unverified | SES had no verified sender and was in the sandbox on 2026-11-27, so no email can be delivered | — |
| The weekly report runs on Mondays | Unverified | The last deployment came up on Tuesday 2026-11-24 and was down by Saturday 2026-11-28, so it spanned no Monday; earlier ones weren't recorded | — |
| Reports render from the real template | Test, Once | `ReportDocumentTest`. The demo's sample report is rendered by the real template (`scripts/build-demo-report.py`) | — |
| On-demand reports and the self-healing download | Unverified | Built and wired; not exercised on the latest deployment | — |
| Checks expire after 90 days; old reports move to Glacier; tables can be restored to a point in time | Code | Configuration only | — |

## Security

| Claim | Status | Evidence | Caveat |
|---|---|---|---|
| The Monitor never connects to a non-public address, redirects included | Test | `PublicAddressTest`: a server on 127.0.0.1 must never see a TCP connection | Covers the addresses the tests name |
| The address guard changed nothing for ordinary sites | Once | 2026-11-27: 32 public sites, the live endpoint among them, gave the same verdict, status code and connection count on the old and new code | Run from a dev machine, not Lambda |
| Saving refuses private, localhost, IPv6-literal and credentialed URLs | Test, Once | `UrlValidationTest` and the app's tests, from one case table. A fuzz of about 6 million URLs (PR #48) | Not checked live, since it needs a sign-in |
| At most 1 MiB of any answer is read | Test | `BoundedBodyTest` | — |
| The plain User-Agent made no site worse | Once | PR #50: the live endpoint and 27 sites behind large CDNs and firewalls, three runs; none worse, four better | — |
| Users can't reach each other's endpoints | Code | Every project route calls `get_project_or_403` | The tests stub it out rather than exercise it |
| User text can't inject HTML into reports or alerts | Test, Code | `ReportDocumentTest` for reports. Alert emails escape the same fields in code | — |
| Each Lambda can touch only what it needs | Code | [`modules/iam`](../sla-monitor-terraform/modules/iam/main.tf) | Exceptions listed in the [threat model](threat-model.md#lambdas-and-aws) |
| An account stops at ten active endpoints | Test | `ProjectLimitTest` | Not checked live, since it needs a sign-in |

## Sign-in

| Claim | Status | Evidence | Caveat |
|---|---|---|---|
| Password sign-up, confirmation and sign-in; Google sign-in, twice | Live | 2026-11-24, in a browser, after PRs #10 and #11 | Before PR #36 added the OAuth `state` |
| An unconfirmed account is sent to confirm its email | Live | 2026-11-24 | — |
| Google sign-in sends and checks an OAuth `state` | Once | 2026-11-27: headless Chrome with Cognito intercepted, and Cognito's echo of `state` checked with a read-only call | A real Google round trip since then: unverified |
| Password reset works | Once | 2026-11-27: headless Chrome with Cognito intercepted | A real reset email: unverified |
| A bring-up leaves no Terraform drift | Live | 2026-11-24: `terraform plan` said "No changes" right after a bring-up (PR #10) | — |

## The app

| Claim | Status | Evidence | Caveat |
|---|---|---|---|
| Layouts hold from 360 px to ultrawide | Once | Headless Chrome screenshots for each change: PR #16 checked 40 combinations of scenario, width (360 to 2560 px) and window; PRs #60 to #62 checked 360 px | Chrome only |
| The About page's gestures and keyboard work in Safari and Firefox | Unverified | Checked in headless Chrome only | — |
| The incident panel follows a real outage | Unverified | 13 fixture scenarios (PR #27) | — |
| An idle tab costs almost nothing | Once | PR #13, measured over CDP with macOS `top`: `/login` from 5.7 to 0.1, the endpoint page from 25.7 to 2.7 | — |
| The demo never calls AWS | Once | PR #32: a full walkthrough in which only Google Fonts went off-origin | — |
| The app's copies of backend rules match | Test, Once | `demo.test.mjs` reads the Python limit and the shared URL cases. 400 of 400 incident sequences matched the Python processor (PR #34) | No standing parity test for the incident rules |

## Cost and scale

| Claim | Status | Evidence | Caveat |
|---|---|---|---|
| A few cents a day while up | Estimate | Pay-per-use services at two endpoints | No bill breakdown recorded |
| Eight workers absorb about eight endpoints that time out | Estimate | From the code: an 18 s probe window and 10 s timeouts | Past that, some endpoints are skipped each run |
| Inactive projects stay cheap until about a thousand | Estimate | A note in `settle_inactive_project` | — |
| A server dripping its headers can hold a worker past 10 s | Code | Inferred from how timeouts apply per read | Not measured |
| The project list stays under Lambda's 6 MB response limit | Code | The list caps its window at 24 h, because ten projects at 72 h could pass 6 MB | An estimate behind the cap |

## README claims

| Claim | Status | Evidence |
|---|---|---|
| "probes them in parallel (eight at a time, so a few slow sites cannot starve the rest)" | Test | `MonitorScanTest` |
| "On status change … it sends an alert via SES" | Code | The rule is tested and the SES call exists, but no email has been delivered |
| "No wildcards on DynamoDB or S3" | Code | True. The wildcards that exist are on SES sending, the SSM path and logging |
| "scoped to exact resource ARNs" (the IAM module) | Code | True for DynamoDB and S3 only: SES sending, the SSM path and logging use wildcards |
| The weekly report "emails the result via SES" | Code | The SES call exists, but no email has been delivered |
| "The API Lambda has no write permission on any table or bucket" | Code | Its one grant beyond reading is invoking the Report Generator |
| "before any request other than `GET /health` reaches a Lambda" | Code | — |
| "validates every field … HTML-escaped before they are rendered into alert emails or the S3 HTML reports" | Test, Code | Tests cover URLs, accepted statuses and report escaping (`UrlValidationTest`, `AcceptedStatusValidationTest`, `ReportDocumentTest`); email and threshold checks and alert escaping are code only |
| "Missing evidence never shows as up" | Test | `frontend/tests/verdict.test.mjs` |
| "an idle dashboard tab costs essentially nothing" | Once | PR #13 |

## Accepted limits

Weighed and kept, because each fix cost more than the limit. Security risks that were accepted are in the [threat model](threat-model.md#accepted-risks).

**Incident records**
- An endpoint paused mid-outage and resumed while still down opens its incident up to an hour late. The fix means rewriting the incident writer's dedupe, and its copies in the app.
- Two missed hourly passes in a row can lose or shorten an outage in the incident record; the checks still hold it. It takes the SLA Processor broken for over an hour, when a backfill is needed anyway, and a deeper window would ripple through the About page, the Pipeline page and the sandbox.

**Explanations in the app**
- In a new endpoint's first hour, incident start times read "or earlier": a weaker claim, never a wrong one, and it clears within the hour.
- Pipeline events look further back than the Monitor's recovery rule does, so in rare cases their wording differs from the alerts.
- The Pipeline page's next-pass line reads one hour where the SLA Processor reads two, so it can be wrong near the end of an hour. The incident panel stays the authority.
- The Pipeline page's run strip trusts the browser's clock for its window edge.
- Pauses aren't recorded, so the Pipeline page can't show them.
- A threshold changed mid-hour re-reads the whole hour by the new threshold, because nothing stores threshold history.

**The endpoint limit**
- Simultaneous creates can pass ten by one or two. An eleventh endpoint harms nobody, and an atomic counter would be new state that can drift.
- The count reads every project the user ever created: negligible at this size, and an index of active projects would be new infrastructure.

**Duplicate runs**
- A duplicate run more than 30 s after another still stores a check: at worst two genuine checks in one minute, never a false one.
- The claim and the check write aren't atomic. A failed write leaves the minute claimed and the day's tally one high, and a transaction would let a failed tally cost the check.
- A claim that fails for another reason, such as throttling, still writes the check, unclaimed: the check is kept.
- A duplicate run still probes the site, which is harmless; filtering earlier could skip a real probe.
- The 30 s gap assumes the one-minute schedule (`MIN_RUN_GAP_MS`).
- The Monitor's asynchronous retries stay on: the claim neutralises a retried run, and PR #63 removed the timeouts that caused them.

**Alerts**
- A failed send isn't retried. A retry queue is new state, and once SES has a verified sender, sends shouldn't fail routinely.
- Alert decisions aren't stored, only logged, for 14 days.

## Still to check, on the next bring-up

- [ ] Signed in: add endpoints up to ten and see the limit screen; force an eleventh through the API and get the 409; delete one and add again.
- [ ] Signed in: saving `http://127.0.0.1` or `http://localhost:3000` is refused with "url must point to a public address".
- [ ] A real Google sign-in and a cancelled one, and a real password reset email.
- [ ] Point one endpoint at a failing URL: the incident panel goes Suspect, Incident open, Recovering, Healthy, and the incident log, day strip and report agree.
- [ ] Once SES has a sender: one DOWN and one UP email, and a weekly report on a Monday.
- [ ] The About page in Safari and Firefox.
- [ ] The Pipeline page, signed in.
