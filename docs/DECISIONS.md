# Decision log

The product owner accepted D1–D4 and the [technology selections](TECH_STACK.md) on 2026-12-31 in RB-202A. Acceptance records direction. All [feasibility checks](ROADMAP.md) are pending. The [RB-201 walkthrough](EXAMPLE.md) records the earlier proposal state. Its gap register remains open wherever detailed contracts are missing.

## Product and budget direction

Build for personal use first. Keep owner isolation and reusable revisions suitable for a future SaaS without adding subscriptions or expanding [V1 scope](../DESIGN.md). Prefer free tiers and minimize recurring infrastructure costs. No host, free allowance, provider price or infrastructure budget is confirmed.

Preserve all [pilot targets and failure modes](../DESIGN.md). The proposed AI ceilings of ₹3 per generation including retries and ₹1,500 per pilot month cover model expenditure only. Reserve before calls. Exhaustion must leave editing and saved exports available. Accounting rules remain open.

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

## Gap status after RB-202B

| [Gap](EXAMPLE.md) | Business status | Remaining work |
| --- | --- | --- |
| G01 | Accepted under D5 and D13 | **Open technical contract and verification.** Define source locators, explicit confirmation records, exact wording bindings and semantic validation. Test unrelated references and edits. |
| G02 | Accepted under D6 | **Open technical contract and verification.** Define answer and Skip persistence, profile revision links and replay handling. Test reopening, repeat submission and reuse. |
| G03 | Open | Authenticated reads, private downloads and ownership tests |
| G04 | Open | Exact inputs, idempotency, durable checkpoints, recovery and retry scope |
| G05 | Open | Billable unit, reservation and usage settlement, uncertain charges and exhaustion |
| G06 | Open | Permissions, redaction, provider handling, retention and deletion across artifacts and backups |
| G07–G11 | Product rules recorded | Import review, ranking inputs and versions, revision history, rendering checks and interview bindings still need interfaces and tests |
| G12–G13 | Open | Operational measurement fields and library labels |

## Unapproved decisions

| ID | Status | Review | Subject |
| --- | --- | --- | --- |
| D7 | Open | RB-202D | External AI processing permissions |
| D8 | Open | RB-202D | Retention and deletion policies |
| D9 | Open | RB-202C | AI generation accounting |
| D10 | Open | RB-202D | Hosting, region and separate infrastructure budget |
| D16 | Open | RB-202C | Recovery and retry behavior |
| D17 | Open | RB-202C | Budget exhaustion behavior |

Preserve [existing failure behavior and pilot constraints](../DESIGN.md) while these policies are reviewed. No schema, API, external processing, hosting choice or deployment is authorized by the product decisions. Keep real candidate data blocked until privacy and lifecycle decisions are resolved and safeguards verified.
