# Development queue

**Current stage 2 · Next task RB-203.** No application features are implemented. Ready means work may begin. Queued items depend on the preceding main row unless specified. RB-203 through RB-206 have explicit dependencies below. Pending subtasks wait for their named dependencies.

| ID | State | Deliverable | Completion evidence |
| --- | --- | --- | --- |
| RB-101 | Done | Scope and limits | [Design](../DESIGN.md) |
| RB-201 | Done | Trace the [PRD example](PRD.md) through [data](DATABASE.md), [API](API_SPECIFICATION.md), [AI](AI_PIPELINE.md) and [scoring](SCORING_ENGINE.md) | [Synthetic walkthrough](EXAMPLE.md) traces linked IDs, two API pairs, Redis unresolved after Skip at 67%, rejection of invented scale and 10,000 users, and the expected export history. References checked. G01–G13 record open contracts and owner choices. Documentation only. |
| RB-202 | Done | Review architecture, business rules, cost, recovery and privacy | A–D evidence below covers [D1–D18](DECISIONS.md), [stack and hosting constraints](TECH_STACK.md), provider restrictions and privacy policy. Policy review only. G01–G13, technical contracts and feasibility gates remain tracked |
| RB-301 | Queued | Only after RB-206 passes the implementation readiness gate, bootstrap the smallest runnable client and API | Document working startup commands and run a smoke test |
| RB-302 | Queued | Save one project privately | Reload succeeds and cross-account access fails |
| RB-401 | Queued | Render one synthetic project | One page, selectable text and correct clickable URL |
| RB-402 | Queued | Import, correct and approve a profile | Text PDF and DOCX pass. Empty or oversized files fail before AI use. |
| RB-501 | Queued | Analyze one pasted job | Classify mandatory, preferred and unclear terms with quotes |
| RB-601 | Queued | Match evidence and clarify | Reproduce the example and score with no model call |
| RB-701 | Queued | Generate and verify a draft | Reject invented metrics and test duplicate and timeout cases |
| RB-801 | Queued | Compare, edit and export | Restore prior revision and block overflow |
| RB-901 | Queued | Generate interview questions | Each question references the intended saved version |
| RB-1001 | Queued | Pilot verification | Record [release checks](TESTING.md) |

## RB-202 decision reviews

Use [G01–G13](EXAMPLE.md) for traceability. Evidence for unfinished rows is required at handoff and has not been produced. Record actual owner decisions separately from proposals in the [decision log](DECISIONS.md).

| ID | Status | Objective | Dependencies | Deliverables | Acceptance criteria | Completion evidence |
| --- | --- | --- | --- | --- | --- | --- |
| RB-202A | Done | Architecture and Technology Decisions | RB-201 and owner approval | D1–D4, stack, boundaries, feasibility plan and task split | Record only approved choices, preserve 67%, separate candidates and open contracts, map 12 modules and five flows | [Decisions](DECISIONS.md), [stack](TECH_STACK.md), [architecture](ARCHITECTURE.md) and [roadmap](ROADMAP.md). Documentation review only |
| RB-202B | Done | Product Business Rules | RB-202A | Owner review of [R1–R8](PRD.md) and G01, G02, G07–G10 | Distinguish approved evidence, clarification, scoring, revision and export rules from open questions. Include normal and failure examples and preserve D4 | [Owner decisions](DECISIONS.md), [BR01–BR12](PRD.md), [coverage and ranking](SCORING_ENGINE.md) and [normal and failure cases](TESTING.md). G01 and G02 business rules accepted, technical contracts and implementation tests open. Documentation only |
| RB-202C | Done | AI Cost and Recovery Policies | RB-202B | G04, G05 and G12 review of snapshots, recovery, accounting and measurement | Trace duplicate, timeout, interruption, uncertain charge and exhaustion against [pilot limits](../DESIGN.md). Record retry scope and unresolved risks | [D9, D16, D17 and OR01–OR15](DECISIONS.md), [synthetic settlement and recovery diagrams](ARCHITECTURE.md), [cost and timing plan](AI_PIPELINE.md) and [C01–C25](TESTING.md). Policy documented. G04, G05 and G12 implementation and feasibility checks remain open |
| RB-202D | Done | Privacy and Data Lifecycle | RB-202C | G06 policy review and G03 access requirements, provider and hosting constraints | Cover consent, redaction, private retrieval, retention, deletion, backups, region and infrastructure budget. Explicitly identify remaining launch blockers | [D7, D8, D10 and follow-ups](DECISIONS.md), [PR01–PR16](SECURITY.md), [deletion and consent flows](ARCHITECTURE.md), [P01–P35 synthetic cases](TESTING.md) and [release blockers](ROADMAP.md). Documentation only |

## Technical documentation before implementation

Follow the [historical gap register](EXAMPLE.md) and [current decision status](DECISIONS.md). RB-202 completion records the owner review. It does not close technical gaps, establish legal compliance or authorize live use. The following tasks require documentation evidence only. RB-301 must stay queued until an explicit passing RB-206 review.

| ID | Status | Objective | Depends on | Relevant documents | Deliverables | Acceptance criteria | Required completion evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RB-203 | Ready | Database and data contracts | RB-202 | [Data](DATABASE.md), [privacy](SECURITY.md), [example](EXAMPLE.md) | Entity relationships, owner and revision invariants, evidence, consent, attempts, ledger, retention and deletion dependencies | Trace G01–G06 through a normal run, duplicate, uncertainty and shared-history erasure without orphaned evidence or duplicate spend | Linked model, synthetic ID trace, transaction and deletion examples, unresolved items |
| RB-204 | Queued | Architecture and API contracts | RB-203 | [Architecture](ARCHITECTURE.md), [API](API_SPECIFICATION.md), [interface](DESIGN_SYSTEM.md) | Authenticated operations, errors, status transitions, worker coordination and revision checks | Cover R1–R8, private retrieval, expiry, ownership denial, conflict, withdrawal, cancellation and recovery against RB-203 | Linked request and response pairs, failure matrix and transition review |
| RB-205 | Queued | AI pipeline and scoring contracts | RB-204 | [AI](AI_PIPELINE.md), [scoring](SCORING_ENGINE.md), [tests](TESTING.md) | Stage input and output contracts, redaction, attribution, scoring and ranking fixtures, expenditure and timing bounds | Reproduce 67%, compound cases and ties. Reject unsupported claims, unsafe dispatch and unbounded cost | Linked deterministic examples, rejection cases, calculations and version trace |
| RB-206 | Queued | Implementation readiness audit | RB-205 | [Requirements](PRD.md), [decisions](DECISIONS.md), [tests](TESTING.md), [roadmap](ROADMAP.md) | Traceability and blocker review of RB-203–RB-205 against G01–G13 and pilot constraints | Account for every gap, distinguish implementation prerequisites from later release experiments and record a pass only when the first synthetic slice has no blocking contract gaps | Linked audit findings, remaining risks, explicit pass or block verdict and first smoke-test criteria |

At handoff update the current stage, next task, state and evidence together. Split a row into smaller tasks if it cannot be reviewed in one change.
