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
- **Benefits and trade-offs.** Users can inspect the estimate, but it cannot predict employer decisions. Partial credit, detailed scoring and project ranking in the [scoring draft](SCORING_ENGINE.md) remain open.
- **Checks and reconsideration.** Reproduce [RB-201](EXAMPLE.md) without a model. Supported mandatory Python and missing preferred Redis give 100 × 2 / (2 + 1) ≈ **67%** after Skip. Changing graduation eligibility must leave coverage unchanged. Revisit if reviewed examples systematically misrepresent priority.

## Open decisions and contracts

| Review | Outstanding work |
| --- | --- |
| [RB-202B](TASKS.md) | G01 evidence and factual confirmation, G02 clarification persistence, G07 import conflicts, G08 detailed scoring and ranking, G09 revisions and restoration, G10 overflow and export behavior |
| RB-202C | G04 snapshot, replay, retry scope and recovery within the baseline failure rules, G05 billable stages, settlement and uncertain expenditure, G12 measurements |
| RB-202D | G06 processing permissions, consent, redaction, provider settings, retention and deletion including derived files and backups. Confirm hosting constraints, region and separate infrastructure budget before live use |
| Technical follow-up | G03 authenticated reads and downloads, G11 interview binding, G13 version labels. Review G03 with privacy and ownership requirements. No API or schema is finalized here |

Hosting selection is open pending compatibility and cost evidence. Do not process real candidate data until privacy and lifecycle decisions are resolved and applicable safeguards verified.
