# Case study: checking the architecture of a small company's ERP

Brevi is a Ukrainian company that sews workwear and resells protective equipment. I develop and maintain its ERP and public website. Priorities come from the owner, and the managers who use the system every day tell me where it gets in their way.

In November 2026 I checked the architecture of this system with my [checklist](checklist.md): first the code structure against the project's own rules, then a full pass through the checklist. Below is what I found, what I changed and what is still open.

## The system

- **Backend:** one .NET 10 application split into 12 business modules (catalogue and prices, commercial offers, CRM, production, warehouse, accounting and others), with PostgreSQL.
- **Frontend:** a React admin for staff and a Next.js public site.
- **Hosting:** Google Cloud Run, Cloudflare in front. About $15–20 a month for everything.
- **Load:** a small team in the admin plus site visitors, about 10,400 requests a day.

## What I found and what I changed

| Before | What I did | After |
| --- | --- | --- |
| Modules called each other's internals directly | Each module got a public contract. Other modules may use only that | All 12 modules talk only through their contracts |
| Some modules depended on each other in both directions | Made dependencies go one way: when one module needs another, it declares what it needs, and the other module provides it | Dependencies go one way |
| Architecture tests covered part of the modules and missed key rules | Added tests for module isolation, layers, folder size and cycles | A change that breaks a rule does not merge |
| The API contract was written by hand | The contract is generated from the code. The admin and the site use a client built from it | A backend change that breaks the frontend shows up as a build error |
| Deploy waited for a manual step | Every merge to the main branch deploys by itself | No manual step |
| A retried request with changed data silently got the result of the first one | The API answers with a conflict error, and the admin form makes a new request key when its data changes | No wrong records from retries |
| Errors came back in several formats | One error format, with an id to find the request in the logs | Easier to find the cause of an error |
| No numbers for speed or reliability | Wrote target values with the owner and measured one month of production logs | See the numbers below |
| No check for vulnerable packages | Dependabot plus a check in CI | Known vulnerable packages are flagged automatically |

## One month in numbers

Measured from production logs, 30 October – 19 November 2026.

| What | Target | Measured |
| --- | --- | --- |
| Reads: 95 % of requests answered within | 1 s | 89 ms |
| Writes: 95 % of requests answered within | 2 s | 1.6 s |
| Requests that ended in a server error | under 1 % | 0.01 % |
| Database size | — | 73 MB |

## Still open

- **Alerts** exist only for part of the targets, starting with failed background messages.
- **Readiness check:** the app can report whether it is ready, but the hosting does not use this yet.
- **Next steps:** an uptime check, a smoke test after each deploy and frontend error tracking.

## What it gave the business

The system itself, by the owner's estimates: a commercial offer takes 5–10 minutes instead of half a day, and the same two managers handle about 20 % more orders. The review made it safer to keep changing:

- **Safer changes.** The main architecture rules are checked by tests on every pull request, not kept in someone's memory.
- **Faster delivery.** A merged change goes live without a manual step.
- **Fewer wrong records.** A retry or a double click no longer creates a second order, payment or message.
- **A clear answer to "is it fast enough?"** There are target values and real measurements to compare them with.
