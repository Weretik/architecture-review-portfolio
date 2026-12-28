# Architecture Review Portfolio

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey)](LICENSE)

How I check the architecture of a system: my checklist and one real example, before and after.

I am a full-stack developer (.NET + React). I build and maintain business systems for two small Ukrainian companies. Here I show how I look for weak spots in such a system, what I fix first and how I make sure a fix does not break again later. Documents only: no client code and no private data.

## The example in short

**The system:** the ERP and public website of Brevi, a workwear manufacturer. A small team uses it every day. The owner's estimates of what it gives the business: a commercial offer takes 5–10 minutes instead of half a day, and the same two managers handle about 20 % more orders.

**Stack:** .NET 10 modular monolith, PostgreSQL, a React admin and a Next.js site, hosted on Google Cloud Run.

| What I found | What I changed | Result |
| --- | --- | --- |
| Modules used each other's internals directly | Each module got a public contract, and other modules use only that | A change in one part of the system no longer breaks another |
| Architecture rules were written down but not checked | The main rules became tests that fail the build | A change that breaks a rule cannot be merged |
| Deploy needed a manual step | Every merge to the main branch deploys by itself | A fix goes live right after it is merged |
| A retried request with changed data silently got the old result | The API now answers with a clear conflict error | No duplicate or wrong orders and payments from retries |
| No numbers for speed or reliability | Wrote target values and measured one month of production | 95 % of reads answered within 0.1 s, server errors on 0.01 % of requests |

**Not done yet:** alerts cover only part of the targets, and the hosting does not yet check that the app is ready before sending it traffic.

The full example, with the "before" and "after" for each point: [case-study.md](case-study.md).

## How I check a system

1. **Numbers first.** How fast, how reliable and how expensive should it be, and how is it now? Without numbers I give no verdict on speed or reliability.
2. **Facts with evidence.** Each point of the checklist gets a mark and a link to the code, test or config that proves it.
3. **Then decisions.** For each finding: fix now, fix later (and when), or leave as is. Each fix goes in its own pull request with a test, so it cannot come back.

I use AI coding tools in my work. The checklist and the automatic checks in CI are how I make sure the code they write follows the architecture.

## What is inside

| Document | What it shows |
| --- | --- |
| [Case study](case-study.md) | The real example: what I found, what I changed, what is still open |
| [Checklist](checklist.md) | The questions I go through, from module boundaries and data to frontend and AI features |
| [Dependency rules](docs/dependency-rules.md) | What may depend on what, and which automatic check enforces each rule |
| [Architecture documents](docs/README.md) | C4 diagrams, module map, 5 decision records (ADRs) and a runbook for server errors |

## Author

[Vitaliy Tsiupin](https://www.linkedin.com/in/vitaliy-tsiupin/), full-stack .NET + React developer.

## License

The documents are licensed under [CC BY 4.0](LICENSE): you may copy and adapt them with credit to the author.
