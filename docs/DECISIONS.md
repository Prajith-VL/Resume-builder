# Decision log

The product owner accepted D1–D4 and the [technology selections](TECH_STACK.md) on 2026-12-31 in RB-202A. Acceptance records direction. All [feasibility checks](ROADMAP.md) are pending. The [RB-201 walkthrough](EXAMPLE.md) records the earlier proposal state. Its gap register remains open wherever detailed contracts are missing.

## Product and budget direction

Build for personal use first. Keep owner isolation and reusable revisions suitable for a future SaaS without adding subscriptions or expanding [V1 scope](../DESIGN.md). Prefer free tiers and minimize recurring infrastructure costs. No host, free allowance, provider price or infrastructure budget is confirmed.

Preserve all [pilot targets and failure modes](../DESIGN.md). The initial pilot AI ceilings of ₹3 per generation including retries and ₹1,500 per pilot month cover model expenditure only. Reserve before calls. Exhaustion must leave editing and saved exports available. RB-202C defines accounting below. Actual costs remain unmeasured.

## D1 — Modular monolith

**Status: Accepted**

- **Context and choice.** A solo developer needs a traceable path from import to export. Use Next.js and one FastAPI backend with [logical modules](ARCHITECTURE.md).
- **Alternatives and reasoning.** Independent services add deployment and coordination work. One undivided handler obscures responsibility for evidence, access and cost. Module boundaries keep those responsibilities reviewable in one backend.
- **Benefits and trade-offs.** Fewer deployments simplify tracing. Long jobs can compete with interactive requests. Preserve durable execution, recovery and budget enforcement without microservices or dedicated queue infrastructure.
- **Checks and reconsideration.** Test owner isolation, interrupted jobs and simultaneous generation alongside profile saves. Revisit boundaries if measured contention prevents the pilot targets after local improvements.

## D2 — Controlled LaTeX rendering

**Status: Accepted**

- **Context and choice.** Preserve meaningful content and links in an editable source and one-page selectable PDF. Use one trusted template. Extract personal fields, hyperlinks and supported formatting preferences from uploaded LaTeX as text only.
- **Alternatives and reasoning.** PDF-only output loses editable source. Exact template replication conflicts with controlled layout. Executing arbitrary uploads is prohibited.
- **Benefits and trade-offs.** A predictable template makes comparison practical but may differ visually from the upload. Escape inputs, isolate compilation and require approval for content cuts.
- **Checks and reconsideration.** Before production approval, verify Tectonic compatibility, offline assets, fonts, isolation on the intended host, page count, text and actual link targets. Revisit compiler choice if deployment fails or template coverage if measured cases cannot fit safely.

## D3 — Synthetic-first AI development

**Status: Accepted**

- **Context and choice.** Use deterministic synthetic responses behind a small provider interface. Gemini is the first intended external provider, conditional on privacy, quality, cost and feasibility checks.
- **Alternatives and reasoning.** Live-first work exposes data and introduces variable costs before verification exists. Multiple providers and orchestration frameworks increase V1 maintenance.
- **Benefits and trade-offs.** Fixtures reproduce failures cheaply but cannot establish live quality or prices. Validate structured responses and factual support separately. Keep V1 to one intended live provider.
- **Checks and reconsideration.** Exercise malformed responses, unsupported claims, redaction, timeouts and spend controls. Require separately authorized synthetic evaluation before live adoption. Reconsider Gemini if it fails any gate.

## D4 — Coverage weights

**Status: Accepted**

- **Context and choice.** Give mandatory requirements weight 2 and preferred requirements weight 1. Keep eligibility independent of coverage.
- **Alternatives and reasoning.** Equal weighting obscures priority. Model-generated scores are harder to reproduce. Fixed weights make contributions explainable.
- **Benefits and trade-offs.** Users can inspect the estimate, but it cannot predict employer decisions. RB-202B extends D4 with [accepted match credits and independent eligibility](SCORING_ENGINE.md). D12 governs project ranking separately.
- **Checks and reconsideration.** Reproduce [RB-201](EXAMPLE.md) without a model. Supported mandatory Python and missing preferred Redis give 100 × 2 / (2 + 1) ≈ **67%** after Skip. Changing graduation eligibility must leave coverage unchanged. Revisit if reviewed examples systematically misrepresent priority.

## RB-202B · Accepted product decisions

The product owner explicitly approved the twelve [V1 business rules](PRD.md) on 2026-12-31. The amendment supersedes earlier proposal labels for these rules only. [RB-201](EXAMPLE.md) remains a historical walkthrough. See [acceptance cases](TESTING.md) for expected results.

| ID | Status | Decision and rationale | Rules |
| --- | --- | --- | --- |
| D5 | Accepted | Evidence and factual confirmation. Require support for each assertion so a valid source ID cannot legitimize invented details. | BR01 |
| D6 | Accepted | Clarification persistence. Preserve answers and skipped questions in context, distinguish reusable approved facts and prevent Skip from creating evidence. | BR02 |
| D11 | Accepted | Master profile management. Reuse approved revisions and resolve competing import values explicitly to protect earlier work. | BR03–BR04 |
| D4 extension | Accepted | Detailed scoring and independent eligibility evaluation. Give Strong 1.0, Partial 0.5, Missing 0 and Unknown 0. Keep uncertainty visible. | BR05–BR06 |
| D12 | Accepted | Intelligent project selection. Explain the six [initial V1 ranking weights](SCORING_ENGINE.md) with evidence and version future changes for reproducibility. | BR07 |
| D13 | Accepted | Editing and unsupported claims. Invalidate and re-verify changed assertions to prevent stale approval. | BR08 |
| D14 | Accepted | Single-page overflow handling. Preserve meaningful content until the user approves cuts. | BR09 |
| D15 | Accepted | Revision restoration. Recover a previous version without losing subsequent work or changing its original evidence. | BR10 |
| D2 export rules | Accepted | Verify the approved revision, text, links and one-page layout before releasing either artifact. Retain the previous valid export on failure. | BR11 |
| D18 | Accepted | Interview preparation. Ground questions in the selected version and separate learning advice from experience. | BR12 |

## RB-202C · Operational decisions

The product owner accepted the following policies on 2026-12-31. Numerical settings are initial pilot controls and planning assumptions. They do not establish provider pricing, enforceable provider billing guarantees or measured performance.

| ID | Status | Decision and rationale |
| --- | --- | --- |
| D9 | Accepted | AI generation accounting and expenditure. Bound the entire operation before dispatch because charging only successful drafts misses failed and uncertain work. |
| D16 | Accepted | Generation recovery, retries and concurrency. Durable ownership and checkpoints protect against lost work and duplicate processing after interruption. |
| D17 | Accepted | Budget exhaustion behavior. Restrict paid work while preserving safe manual workflows, prior results and factual verification. |

### Operational rule index

The linked sections of [architecture](ARCHITECTURE.md), [AI workflow](AI_PIPELINE.md), [user requirements](PRD.md) and [tests](TESTING.md) detail the mechanisms and expected outcomes. This index defines the accepted policy.

| Rule | Decision | Policy |
| --- | --- | --- |
| OR01 | D9 | One tailored draft from frozen inputs is one logical generation. Count every related provider attempt. Account for independent operations separately under the same monthly cap. |
| OR02 | D9 | Cap each logical generation at ₹3 including corrections and retries. Bound every paid operation before dispatch. |
| OR03 | D9 | Limit monthly AI expenditure to ₹1,500. Preserve outstanding obligations across resets. |
| OR04 | D9 | Commit admission, idempotency, job and reservation atomically. Never admit against the same available money twice. |
| OR05 | D9 | Settle each distinct usage event once, including chargeable failures. Release only confirmed unused funds. |
| OR06 | D16 | Scope an idempotency key to account and operation. Match immutable input fingerprints on replay. Reject conflicting reuse. |
| OR07 | D16 | A lightweight worker claims durable PostgreSQL jobs with exclusive, expiring execution ownership. |
| OR08 | D16 | Resume from the last compatible validated checkpoint. Preserve historical inputs and processing versions. |
| OR09 | D16 | Allow at most one automatic provider retry across a generation, subject to safety, authorization, cost and deadline. |
| OR10 | D16 | Limit provider requests to 30 seconds. Target preview p95 under 90 seconds including queues, excluding user clarification time. |
| OR11 | D9, D16 | Preserve uncertain spend and reconcile before repeating potentially processed work. Cancellation cannot erase charges. |
| OR12 | D16 | Pilot for 100 accounts and 10 concurrent users. Limit active generations globally to three and active plus queued to one per account. |
| OR13 | D16 | Admit up to seven waiting jobs, FIFO among eligible jobs. Queue wait limit 30 seconds, clarification expiry 24 hours, suggested polling every 2–5 seconds. |
| OR14 | D17 | Block unaffordable AI work. Keep manual and deterministic work available. Require all checks for new exports. |
| OR15 | D9, D17 | Default to synthetic development. Isolate explicitly authorized synthetic evaluation and conditional production. No live use authorized here. |

### Initial expenditure plan · OR02–OR03

| Generation stage | Planning ceiling |
| --- | ---: |
| JD analysis | ₹0.40 |
| AI-assisted matching | ₹0.20 |
| Resume generation | ₹1.20 |
| Claim verification | ₹0.50 |
| Corrections and retry reserve combined | ₹0.70 |
| **Total** | **₹3.00** |

| Monthly use | Planning allocation |
| --- | ---: |
| Resume generation | ₹1,200 |
| Interview preparation | ₹150 |
| AI profile extraction and editing | ₹75 |
| Contingency | ₹75 |
| **Total** | **₹1,500** |

₹1,200 ÷ ₹3 = **400** full-cost generations. For the [500-generation capacity target](../DESIGN.md), ₹1,200 ÷ 500 = **₹2.40 maximum average** within this allocation. Capacity and affordability require separate experiments. Planning allocations do not authorize automatic transfers, higher limits or additional charges.

### Period accounting · OR03

Use **Asia/Kolkata** consistently, from local midnight on the first day inclusive to the next month's first midnight exclusive. Use one configured accounting zone for all users and persist the period identity. A hold belongs to its reservation month. Late usage settles against that hold in its original period. Reconcile discrepancies there, never as a second charge in the new month.

Start a fresh period without rolling unused allowance forward. Keep prior open holds visible and reserved in their original ledger until evidenced settlement or release. Any new reservation uses the current period and respects the remaining lifetime generation cap. Never duplicate a hold across ledgers. If liability could fall in the new provider period and cannot be bounded, block affected new spend until reconciled. Keep the maximum applicable reservation outstanding until reconciliation. Validate provider period alignment and release evidence before live adoption.

### Operating modes · OR15

| Mode | Inputs and provider | Spending boundary |
| --- | --- | --- |
| Development (default) | Synthetic fixtures, deterministic provider, deny external calls | Zero external AI expenditure |
| Evaluation | Explicitly enabled live provider with synthetic data only, separate authorization before paid processing | ₹100 ceiling. Separate authorization required before any live expenditure |
| Production | Approved provider configuration, consented and permitted candidate data only after privacy and operational gates | ₹1,500/month, ₹3 per generation, three active generations globally |

Separate credentials, configuration, data, ledgers and telemetry by environment. Missing or inconsistent configuration must disable live calls. Never fall back to a live provider or borrow another mode's allowance.

## RB-202D · Privacy and infrastructure

On 2026-12-31 the product owner accepted [PR01–PR16](SECURITY.md) and the follow-ups below. D1–D18 are accepted design decisions. No processing permissions have been exercised and no vendor capability, legal compliance, price or runtime result is established.

| ID | Status | Decision and rationale |
| --- | --- | --- |
| D7 | Accepted | External AI processing permissions. PR01–PR05 and PR15 require informed consent, minimized reviewed inputs, approved provider configuration and enforced withdrawal. Keep external processing disabled until separately authorized. |
| D8 | Accepted | Data retention and deletion. PR06–PR12 limit source retention, preserve only necessary evidence, protect private retrieval and make confirmed erasure take precedence over ordinary history. |
| D10 | Accepted | Hosting and infrastructure strategy. PR13–PR14 and PR16 require bounded isolated processing and location, backup and cost review. Prefer suitable Indian regions and free tiers. Host selection and any paid infrastructure require separate validation and authorization. |

### Approved clarifications

- **D4 and D12.** Apply [AND, OR and equivalent requirement rules](SCORING_ENGINE.md) before scoring. Resolve project ties by mandatory coverage, evidence strength, recency, then stable project identifier. Keep eligibility independent.
- **D13 and D15.** Use [optimistic concurrency](PRD.md) with revision checks, reject conflicting writes and preserve unsaved work where feasible. Offer reload, comparison or an intentional new revision.
- **D9.** Use Asia/Kolkata and the OR15 evaluation ceiling above. Bound interview preparation at ₹1, independent rewriting at ₹0.50 and AI profile extraction at ₹1 per request. Separately authorized full regeneration gets a new ₹3 generation limit. Preserve maximum unresolved exposure across periods. These are pilot ceilings, not price quotes.
- **D16.** Enforce a 120-second active processing deadline including queue waits and excluding user-controlled clarification. Maintain the 30-second provider timeout and under-90-second preview p95 objective. At most one automatic retry per generation requires safe repetition, available funds, remaining retry allowance, sufficient deadline and valid authorization.
- **Baseline alignment.** The [AI timeout row](../DESIGN.md) says “After 30 s, retry once within budget.” This omits safety, authorization, remaining time and the shared generation allowance. Proposed minimal replacement for that sentence only — “After a timeout of up to 30 s, retry only if safe, authorized, within budget and deadline, and the generation’s single automatic retry remains unused.” Unknown outcomes follow OR11. The 500 KB LaTeX limit specializes the general 5 MB file cap.

## Gap status after RB-202D

For each of G01–G06 the policy is accepted. **Technical contract, implementation and runtime validation are each outstanding** for all six. The [technical documentation queue](TASKS.md) retains these dependencies.

| [Gap](EXAMPLE.md) | Business status | Remaining work |
| --- | --- | --- |
| G01 | Accepted under D5 and D13 | **Open technical contract and verification.** Define source locators, explicit confirmation records, exact wording bindings and semantic validation. Test unrelated references and edits. |
| G02 | Accepted under D6 | **Open technical contract and verification.** Define answer and Skip persistence, profile revision links and replay handling. Test reopening, repeat submission and reuse. |
| G03 | Accepted under D8 | Bind owners, revisions, artifacts, status and deletion restrictions. Specify retrieval, grant renewal and denial APIs. Enforce session, RLS, private bucket and service boundaries. Test direct and indirect access, expiry and revocation. |
| G04 | D16 operational policy accepted, implementation open | Persist frozen input and attempt relationships. Specify atomic claims and checkpoint writes, status, cancellation and resume APIs. Build worker ownership checks and test concurrent requests, restarts and stale writers. Verify provider replay evidence. |
| G05 | D9 and D17 operational policy accepted, implementation open | Link period, operation, reservation, attempt and usage. Specify admission and settlement transactions, reconciliation and error APIs. Implement worker accounting. Verify price bounds, usage reporting and concurrent settlement under failure. |
| G06 | Accepted under D7, D8 and D10 | Define consent event, provenance, dependency and deletion records and APIs. Enforce dispatch and erasure checks. Configure storage, cleanup workers, backup and restore controls. Verify provider handling, locations, residual data, cleanup failures and recovery in runtime tests. |
| G07–G11 | Product rules recorded | Import review, ranking inputs and versions, revision history, rendering checks and interview bindings still need interfaces and tests |
| G12–G13 | Open | Measurement requirements documented, telemetry implementation, runtime evidence and library labels pending |

## Validation still required

The [release conditions](ROADMAP.md) govern live use. Pending-review timing, supported URL schemes, decompression bounds, provider evidence, actual data locations, hosting compatibility, affordability and deletion guarantees still need review. No schema, endpoints, deployment, provider spending or candidate transmission are authorized here.
