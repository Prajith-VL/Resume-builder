# Delivery roadmap

Build for personal use with the [accepted modular architecture](ARCHITECTURE.md). Follow [task dependencies](TASKS.md). Keep [V1 scope and pilot limits](../DESIGN.md) unchanged. The stages below describe planned demonstrations. Acceptance of [D1–D4](DECISIONS.md) establishes direction only.

## Stage gates

| Stage | Demonstration | Gate |
| --- | --- | --- |
| 1. Requirements | Review scope and exclusions | [Design](../DESIGN.md) recorded |
| 2. Architecture | Trace [Python and Redis](EXAMPLE.md), review the sample export plan and record architecture, business, cost and privacy decisions | RB-201 and RB-202 policy review complete. Require [RB-203 through RB-206](TASKS.md) technical contracts and readiness evidence before RB-301 |
| 3. Foundation | Start Next.js and one FastAPI backend, save a synthetic project, reload and attempt cross-account access | [R1](PRD.md) passes. Record identity, synthetic response and preliminary hosting checks |
| 4. Master profile | Render a controlled sample early, then import, correct and reuse a linked project | R2 passes. Record extraction, link, compiler and one-page checks |
| 5. Job analysis | Identify mandatory, preferred and unclear text with quotes | R3 passes. Test malformed structured analysis and simulated usage |
| 6. Matching | Explain supported Python, skip Redis and show eligibility separately | R4 passes with 67% without a model call |
| 7. Generation | Produce a traceable synthetic draft, reject invented metrics and recover interrupted work | R5 passes. Check duplicate requests, timeouts and simulated spending |
| 8. Studio | Compare, edit, recheck, restore and export | R6 and R7 pass. Preserve prior valid exports on failure |
| 9. Preparation | Ask questions from a frozen revision after a profile change | R8 passes. Keep practice advice separate |
| 10. Pilot | Repeat for another job, exercise failure cases and measure pilot load | [Release checklist](TESTING.md) has recorded results, including operational and privacy evidence |

## Early feasibility experiments

Use synthetic fixtures only. For each planned experiment record input, revision, environment, expected and observed results, limitations and the decision affected. No experiment is reported as run here.

| When | Experiment | Evidence needed |
| --- | --- | --- |
| Stage 3 | Supabase Auth, PostgreSQL ownership and applicable RLS | A saves and reloads, B cannot read or modify even via a foreign reference. Repeat for private objects at stage 4 |
| Stage 3 | Deterministic provider and structured validation | Accept a well-formed fixture, reject malformed output and show that a structurally valid invented metric still needs evidence checks |
| Stages 3–4 | Hosting compatibility | Assess Vercel and compare Railway and Render against the same API and rendering needs. Check session handling, upload limits, interrupted work, offline assets, isolation, region and recurring costs. Record untested assumptions |
| Stage 4, RB-401 | Trusted LaTeX via Jinja2 and intended Tectonic compiler | Test offline compilation, fonts and escaped fields in isolation. Require editable source and one selectable page. Force overflow and compile failure. Confirm no faulty publication |
| Stage 4, RB-402 | PDF extraction using pypdf | Compare text, order and annotations with known input. Reject an empty scan before AI use |
| Stage 4, RB-402 | DOCX extraction using python-docx | Check split text runs, paragraphs and link targets. Reject corrupt or oversized input |
| Stage 4, RB-401 and RB-402 | Hyperlink preservation | Compare labels and exact targets from PDF, DOCX and optional LaTeX through approved profile to both exports. Flag conflicts and block missing links |
| Stages 3–5, repeat at 7 | AI cost measurement | Replay [simulated usage](EXAMPLE.md), retries, duplicate reservations and exhaustion. Separate simulated spend from observed charges. Before live adoption compare authorized synthetic evaluation usage and actual pricing against both pilot caps |

## Early operational experiments · RB-202C

Use the [25 synthetic cases](TESTING.md) and [monitoring plan](AI_PIPELINE.md). These are scheduled checks, not reported measurements.

| Stage | Experiment | Required evidence |
| --- | --- | --- |
| 3 · Before provider integration | Race duplicate submissions, different accounts competing for the last ₹3 and duplicate usage notices | One durable job per key, no negative availability, one posting per charge and rollback on failed commit |
| 3–4 | Interrupt PostgreSQL-backed processing before and after simulated dispatch, restart workers and submit stale results | Recover checkpoints, reject stale writes, retain uncertain exposure and never issue an unsafe repeat |
| 3–4 | Fill three active slots and seven waiting places, race clarification resumption and restart during queue wait | Account limits, FIFO admission, wait expiry, preserved original timestamps and released slots |
| 3–5 | Simulate maximal token categories, exchange rates, pricing changes, failed attempts and usage arriving after reset | Exact upper bounds, conservative refusals, notification thresholds, reconciliation and application expenditure per completed generation |
| 5–7 · Conditional evaluation | After separate authorization, compare predicted bounds with provider usage reports for synthetic inputs | Confirm request correlation, chargeable failures, duplicate notices, late outcomes and price coverage. Escalate missing evidence before adoption |
| 4–7, repeat at 10 | Measure submission to preview under normal and burst workloads | Separate simulated and observed timings, active p95, wall time, clarification, queue delays, failure and rejection rates. Assess the 90-second target and ₹2.40 average independently |

## Privacy and infrastructure experiments

Plan these checks in RB-203–RB-206 and execute them with synthetic fixtures when the corresponding capability exists. Keep deployment and external access separately authorized.

| When | Experiment | Evidence required before real data |
| --- | --- | --- |
| Stage 3 | Exercise two identities, expired sessions, private grants, role policies and conflicting saves | Direct and indirect denials, grant expiry, rejection of stale writes and safe recovery |
| Stages 3–4 | Evaluate [hosting candidates](TECH_STACK.md) and run isolated processing trials | Verified region, transfers, quotas, costs, worker duration, compiler isolation, resource bounds and cleanup after interruption |
| Stage 4 | Simulate upload expiry, shared evidence erasure, account closure and failed cleanup | Time-stamped synthetic inventories across records, private objects and derivatives, no residual access |
| Stages 4–7 | Race withdrawal and deletion with dispatch and late results. Test embedded instructions and residual identity in every operation | No unauthorized transmission, no stale writes, conservative usage reconciliation and sanitized telemetry |
| Before any real input | Conduct isolated backup restoration and incident exercises | Provider evidence for backup locations and expiration, replay of pending deletions, no resurrected access, remediation and repeat checks |

## Conditions for moving beyond fixtures

- Require [PR01–PR16 validation](SECURITY.md), [P01–P35 evidence](TESTING.md), applicable privacy and legal review, verified provider configuration and handling, consent, redaction, retention and explicit operational authorization before any real candidate processing. Keep real inputs disabled if evidence is missing.
- No external model call is authorized by this roadmap. A separately authorized, synthetic-only Gemini evaluation needs privacy and spend controls first. Require evidence of quality, privacy, cost and feasibility before adopting live processing.
- Require compiler and deployment compatibility evidence before production approval. Hosting selection and infrastructure budget remain open. Prefer free tiers without assuming availability.
- Keep job tracking, repository imports and mock interviews outside V1. See [deferred technologies](TECH_STACK.md) for exclusions from initial engineering.
