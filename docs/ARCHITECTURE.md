# V1 architecture · Modular monolith

[Decision D1](DECISIONS.md) places one Next.js frontend in front of a single modular FastAPI backend. Personal use comes first. Enforce account isolation from the first save so future SaaS use does not require a new ownership model. Keep one backend deployment boundary during initial development. The diagrams show responsibilities and information flow. The [data model](DATABASE.md) and [API](API_SPECIFICATION.md) remain drafts.

## System boundaries

~~~mermaid
flowchart TD
  B[Browser] --> N[Next.js frontend]
  N --> A[Supabase Auth]
  N --> F[FastAPI modular monolith]
  F --> P[(Supabase PostgreSQL)]
  F --> S[Private Supabase Storage]
  F --> I[Isolated document processing]
  F --> M[Deterministic synthetic provider]
  F -.-> G[Conditional Gemini API]
~~~

| Boundary | Responsibility and limit |
| --- | --- |
| Browser | Collect uploads, job text and review actions. Keep unsaved edits visible in the open tab. Display the PDF.js preview. Treat all client inputs as untrusted |
| Next.js frontend | Present forms, signed-in navigation, evidence, eligibility, scores, diffs, progress and recovery. Keep preview distinct from final export. Never decide access, spend or claim validity |
| FastAPI backend | Validate identity, ownership and inputs. Orchestrate modules, enforce [failure behavior](../DESIGN.md) and control all private operations and provider calls |
| Supabase PostgreSQL | Persist owner-scoped records, revisions, checkpoints and financial state. Support transactional consistency and RLS where applicable. Exact schema and concurrency mechanisms remain open |
| Supabase Auth | Establish session identity. Access to a specific record or file still requires authorization |
| Private Supabase Storage | Hold validated originals and checked artifacts under private access controls. A file key alone grants no access |
| Provider boundary | Accept only permitted, minimized data. Return untrusted structured candidates. No direct access to storage, approvals or exports |
| Isolated processing environment | Bound parsing and compilation resources, separate untrusted inputs from trusted templates and clean temporary files. No network or shell execution during compilation. Deployment mechanism remains open |

Apply [security controls](SECURITY.md) across boundaries, including encryption in transit and at rest, server-side secrets and exclusion of raw documents and sensitive prompts from logs. “Local” processing stays within the application trust boundary and outside the AI provider.

## Logical backend modules

~~~mermaid
flowchart TD
  A[Authentication and ownership] --> P[Profile management]
  A --> C[Generation coordination and cost]
  A --> R[Resume revisions]
  D[Document importing] --> E[Evidence management]
  E --> P
  P --> M[Matching and scoring]
  C --> J[Job description analysis]
  J --> M
  M --> G[Resume generation]
  G --> V[Claim verification]
  E --> V
  V --> R
  R --> T[Document rendering]
  R --> Q[Interview preparation]
~~~

Arrows show selected collaborations inside FastAPI. All private entry points require ownership checks, and every model operation is subject to coordination controls.

| Module | Owns | Boundary |
| --- | --- | --- |
| 1. Authentication and ownership | Validate session identity and authorize each record, reference and download | Ignore caller-supplied ownership |
| 2. Profile management | Present conflicts, accept corrections and save approved reusable revisions | Preserve earlier inputs when the profile changes |
| 3. Document importing | Validate size, type and parseability before persistence or AI use. Extract PDF and DOCX text, contacts and links plus supported LaTeX preferences | Never execute uploaded LaTeX or approve extracted facts |
| 4. Evidence management | Connect reviewed facts to source locations or explicit confirmation | Keep proposed work and unsupported suggestions out of evidence |
| 5. Job description analysis | Classify mandatory, preferred and unclear terms, preserve exact quotes and identify eligibility conditions | Do not infer candidate experience from job text |
| 6. Matching and scoring | Compare approved facts, surface clarifications and calculate profile and resume coverage separately | Keep eligibility separate. Skip remains unresolved. Apply accepted Strong, Partial, Missing and Unknown credits and separate D12 ranking |
| 7. Resume generation | Explain project selection and draft editable wording using relevant evidence IDs | Cannot approve claims or publish files |
| 8. Claim verification | Check wording, ownership, quantities and dates against evidence. Flag unsupported additions | A valid reference alone cannot establish support |
| 9. Resume revision management | Show changes, preserve history and source profile, invalidate affected checks after edits and record approval | Do not silently overwrite or cut content |
| 10. Document rendering | Prepare trusted source, coordinate isolated compilation and check the artifact pair | Publish only checked output for the approved revision |
| 11. Interview preparation | Ground questions in the selected saved version and recommend practice for gaps | Never insert recommendations into resume content |
| 12. Generation coordination and cost management | Bind requests to inputs, deduplicate, checkpoint, recover, enforce consent, redaction and budget gates, and account for usage | No paid call without reservation. Apply D9, D16 and D17. Worker and ledger contracts remain open |

## Generation data flow

~~~mermaid
flowchart TD
  U[Owner and exact profile and job inputs] --> C[Persist or reuse generation]
  C --> A[Analyze quotes and match evidence]
  A --> Q{Clarification needed?}
  Q -->|Yes| H[Review answer or Skip]
  Q -->|No| S[Select supported project facts]
  H --> S
  S --> B{Consent, redaction and budget clear?}
  B -->|No| P[Pause and preserve progress]
  B -->|Yes| W[Simulate structured response and usage]
  W --> V{Structure and evidence valid?}
  V -->|No| X[Reject unsupported content and show gaps]
  X -->|Source-backed correction| V
  V -->|Yes| R[Review editable draft]
  R -->|Edit| V
  R -->|Approve verified revision| F[Save approved version]
~~~

Start with [RB-201](EXAMPLE.md) fixtures behind the small provider interface. Run comparison deterministically without a model. Python contributes 2 of 3, Redis contributes zero after Skip and graduation stays separate. Expect **67%**. Exercise the same validation path with malformed output and the invented 10,000-user claim. Corrections return to review without automatic model retries. Recheck any changed claim.

Simulate usage and failures without external calls. Apply consent, minimization and budget checks before **every** model operation, including any future model-assisted analysis or preparation. Use structured validation followed by factual review. Gemini remains conditional under [D3](DECISIONS.md).

### Durable coordination · OR04, OR06–OR08, OR12–OR13

Use PostgreSQL and a lightweight worker in the existing FastAPI codebase. No dedicated queue service is needed. These are required transaction outcomes. Schema, locking strategy, API payloads, lease intervals and runtime proof remain open under [G04 and G05](DECISIONS.md).

1. Authenticate and check ownership, then look up the account, operation type and idempotency key. Compare a stable fingerprint of the requested input revisions and options. Return the original job or result on a match, including terminal outcomes. Reject changed inputs under that key with 409. Do this before testing current capacity.
2. Validate inputs and permissions. Check admission limits, calculate [maximum potential cost](AI_PIPELINE.md) and check available funds. In one transaction serialize competing admissions, recheck key, inputs, capacity and allowance, then commit the durable job, queue position or active claim and reservation together. On races return the winner for the same key. Roll back all changes on failure. Acknowledge only after commit. No external call inside this transaction. For a resumed job, update that record under the same admission controls and reserve only the uncovered amount.
3. Double-clicks, network retries and resubmission after refresh reuse the original key. Reopening reads existing status without submission. Changed job text or profile revision needs a new operation and key. Explicit regeneration requires fresh authorization, admission and a new key even with identical inputs. Fingerprints never permanently prohibit regeneration.

~~~mermaid
flowchart TD
  A[Authenticate and authorize] --> B{Scoped key exists?}
  B -->|Yes| C{Same fingerprint?}
  C -->|Yes| D[Return original job or result]
  C -->|No| E[Reject conflicting reuse]
  B -->|No| F[Validate inputs and check admission and cost]
  F --> G{Atomic admission outcome}
  G -->|Lost key race| B
  G -->|Denied| H[No new job or hold]
  G -->|Committed| I[Acknowledge one job and reservation]
~~~

### Processing clock and authorization

Count active elapsed time from submission across all queue waits, attempts, delays, recovery and restarts. Pause only for user-controlled clarification. Persist elapsed time and the waiting interval so a new lease or retry cannot reset the 120-second deadline. Queue expiry is 30 seconds per admission or the remaining active deadline, whichever comes first. Each provider request gets at most 30 seconds and no more than remaining time. The under-90-second preview p95 includes queue time and is a performance objective.

At the active deadline stop execution and invalidate outstanding ownership. End as FAILED_FINAL when no further processing time remains and exposure is known. Use RECONCILIATION_REQUIRED for uncertain submissions and settle separately without automatic replay. Do not resume expired work on a late response. Preserve authorized drafts and prior exports. Apply [OR09–OR11](AI_PIPELINE.md) before every retry.

### Generation lifecycle

The following internal states are separate from financial status, resume approval and export checks. The [draft API](API_SPECIFICATION.md) needs a mapping for these states. A refusal before admission has no job state. RUNNING and VERIFYING consume active slots, including retry delays. QUEUED consumes a waiting place. All other states release processing capacity.

~~~mermaid
stateDiagram-v2
  [*] --> QUEUED
  [*] --> RUNNING
  QUEUED --> RUNNING : eligible claim
  QUEUED --> FAILED_RETRYABLE : queue timeout
  QUEUED --> FAILED_FINAL : active deadline
  QUEUED --> CANCELLED
  RUNNING --> WAITING_FOR_USER
  WAITING_FOR_USER --> QUEUED : readmitted
  WAITING_FOR_USER --> RUNNING : slot available
  WAITING_FOR_USER --> FAILED_FINAL : deadline after answer
  FAILED_RETRYABLE --> FAILED_FINAL : active deadline
  WAITING_FOR_USER --> CANCELLED : cancel or expire
  RUNNING --> VERIFYING
  VERIFYING --> RUNNING : authorized correction
  VERIFYING --> PREVIEW_READY
  RUNNING --> FAILED_RETRYABLE
  VERIFYING --> FAILED_RETRYABLE
  RUNNING --> FAILED_FINAL
  VERIFYING --> FAILED_FINAL
  RUNNING --> RECONCILIATION_REQUIRED
  VERIFYING --> RECONCILIATION_REQUIRED
  RUNNING --> CANCELLED
  VERIFYING --> CANCELLED
  RECONCILIATION_REQUIRED --> FAILED_RETRYABLE : safe recovery established
  RECONCILIATION_REQUIRED --> FAILED_FINAL : cannot recover
  RECONCILIATION_REQUIRED --> CANCELLED
  FAILED_RETRYABLE --> QUEUED : readmitted
  FAILED_RETRYABLE --> RUNNING : eligible claim
  FAILED_RETRYABLE --> CANCELLED
  PREVIEW_READY --> [*]
  FAILED_FINAL --> [*]
  CANCELLED --> [*]
~~~

WAITING_FOR_USER expiry and user cancellation both end in CANCELLED with distinct reasons. A direct RUNNING transition requires an atomic worker claim. Otherwise use QUEUED if space exists. Automatic safe retries stay within the current active state. FAILED_RETRYABLE preserves compatible work for authorized resumption without resetting spend or retry counters. FAILED_FINAL ends this operation when correction requires different inputs or safe recovery is impossible. PREVIEW_READY means a checked preview is available, never approval for export. Cancellation stops further work and invalidates execution ownership. Do not reopen terminal jobs on late events.

### Capacity and ownership

- Enforce [pilot limits](DECISIONS.md) transactionally across workers. One account cannot occupy a second active or queued position. If busy, point to the existing job. When three slots are active, accept up to seven eligible waiters. Refuse further admissions without a hold. Select the oldest eligible accepted job first, including after restart. Do not let new arrivals bypass waiters.
- **Synthetic burst.** Ten simultaneous eligible users with sufficient funds yield 3 active + 7 queued = 10. If no slot frees within 30 seconds, all seven waiters time out to FAILED_RETRYABLE. Free their positions and release confirmed unused funds. A 90-second preview is not guaranteed.
- Preserve the queue timestamp across refresh and restart. A closed browser does not cancel work. Suggest status polling every 2–5 seconds. Reopen by authorized lookup.
- WAITING_FOR_USER retains validated context but occupies neither queue nor active slot. Release unneeded funds when no operation or liability remains. Expire unanswered requests after 24 hours to CANCELLED. Answer or Skip must pass ownership, version, authorization, per-user, global, deadline and budget checks again. Join the FIFO tail if needed. If blocked, preserve the answer and checkpoint in WAITING_FOR_USER with a pending resumption reason, without dispatch or a second job. The unanswered expiry applies only while unanswered. Allow another admission attempt when the restriction clears.
- A worker atomically claims eligible work with a unique execution epoch and expiring lease. Heartbeats renew only the current unexpired owner. Check the epoch and authorization before dispatch and on every checkpoint, status or result write. Reject a second live claim. On expiry invalidate the old epoch before recovery and release its slot once. Expiry alone cannot prove that a provider stopped. A stale result may supply billing evidence but cannot overwrite a newer draft.

### Validated checkpoints and interrupted work

Checkpoint frozen input validation, requirement extraction, matching, clarification resolution, project selection, draft generation, claim verification and preview preparation after validating each result. Bind the owner, profile and job description revisions, analysis version, clarification snapshot, prompt version, model identifier, scoring and ranking versions, template version and processing attempt as applicable. Freeze later answers with their dependent stages. Preserve historical snapshots through ordinary edits. Reuse only matching dependencies. Resume from the last compatible validated checkpoint and invalidate affected downstream work. A changed source revision starts a distinct request.

Persist an attempt identity and dispatch intent before external submission. Record provider references when available. On restart inspect persisted state before dispatch. A crash between possible submission and durable response storage is uncertain even without a provider ID. Do not infer safety from an absent response.

~~~mermaid
flowchart TD
  A[Restart or expired ownership] --> B[Invalidate stale epoch and inspect attempt]
  B --> C{Possible unresolved submission?}
  C -->|Yes| D[RECONCILIATION_REQUIRED]
  C -->|No| E[Find last compatible validated checkpoint]
  E --> F{Safe recovery possible?}
  F -->|No| G[FAILED_FINAL]
  F -->|Yes| H[FAILED_RETRYABLE]
  H --> I[Recheck authorization, time, capacity and funds]
  I -->|Admitted| J[Resume with new ownership]
  I -->|Denied| K[Keep checkpoint without dispatch]
~~~

### Financial lifecycle · OR04–OR05, OR11

Maintain a separate financial history for each operation and attempt. Use integer minor units or exact fixed-point amounts, retaining precision for fractional unit prices and rounding maximum reservations upward. Never use binary floating point for money.

**Available budget = monthly limit − settled expenditure − outstanding reservations.** Outstanding includes held, consumed but unsettled and uncertain portions, each counted once. Only the uncommitted balance of an existing hold is available to its own job. Do not subtract it twice or let other jobs spend it.

~~~mermaid
flowchart TD
  A[Bound cost and check funds] --> B{Atomic admission succeeds?}
  B -->|No| N[No new liability]
  B -->|Yes| R[RESERVED]
  R -->|Confirmed unused| L[RELEASED]
  R -->|Usage recorded| C[CONSUMED]
  R -->|Uncertain| U[RECONCILING]
  C -->|Disputed| U
  C -->|Unique confirmed usage| S[SETTLED]
  U -->|Confirmed charge| C
  U -->|Confirmed unused| L
  C -->|Separate unused remainder confirmed| L
~~~

States apply to portions of a reservation. RESERVED protects the maximum. CONSUMED records observed usage pending settlement, including chargeable failures. SETTLED posts confirmed costs. RELEASED returns only confirmed unused funds. RECONCILING keeps the potentially owed amount outstanding. A preview can exist before final settlement. A cancelled job can still owe money.

In a separate transaction match usage to the original attempt and period, deduplicate the provider event and underlying charge, reconcile estimate against reported usage, transfer the confirmed portion from outstanding to settled and release only confirmed surplus. Duplicate notifications make no change. Record later differences as traceable adjustments without posting the full charge twice. Freeze affected admissions and escalate unbounded discrepancies. Application idempotency cannot guarantee provider billing behavior.

**Synthetic settlement.** Start with ₹100 available. Reserving ₹3 leaves ₹97. Settle ₹1.20 and release ₹1.80, leaving **₹98.80**. The separate [RB-201 example](EXAMPLE.md) starts with ₹1,400 available and ends with ₹1,398.80. Neither is an observed bill.

### Unknown outcomes

~~~mermaid
flowchart TD
  A[Unknown processing or charge] --> B[Stop replay and preserve hold and checkpoints]
  B --> C[Match late response or usage to attempt]
  C --> D{Reliable evidence?}
  D -->|No| E[Retain conservative exposure and escalate]
  D -->|Yes| F[Settle once and release confirmed surplus]
  F --> G{Execution still recoverable?}
  G -->|Yes| H[Validate recovered work before readmission]
  G -->|No| I[Keep terminal state or fail safely]
~~~

For an interrupted active job enter RECONCILIATION_REQUIRED. A billing-only discrepancy after completion leaves the terminal job intact. Quarantine late responses, validate ownership, versions and evidence, and never apply stale output directly. A matched response may support a recovered checkpoint under current ownership. Repeat only with proof that repetition is safe. When individual charges cannot be identified, retain the maximum applicable reservation until reconciliation. Provider request identifiers, usage granularity, notification deduplication, reconciliation deadlines and any manual release or write-off policy require feasibility evidence or owner review.

## Authentication and ownership

~~~mermaid
flowchart LR
  U[Browser via Next.js] --> A[Supabase Auth]
  A --> S[Session]
  S --> V{FastAPI validates session}
  V -->|Invalid| N[401]
  V -->|Valid| O{Owner and references authorized?}
  O -->|Missing or denied| D[404]
  O -->|Allowed| R[Scoped records and applicable RLS]
  O -->|Allowed| F[Private file operation]
~~~

The [draft API](API_SPECIFICATION.md) defines missing-session and inaccessible-object responses. Repeat authorization on reads, changes, exports and downloads. Test with two synthetic accounts, including indirect references and database access paths. Session transport, private retrieval and delivery contracts remain G03.

## Privacy boundaries and lifecycle

[PR01–PR16](SECURITY.md) govern all diagrams below. External processing paths are conditional. The worker runs under least privilege. Isolated parsing stays within the application boundary. No external provider can access private storage or authorize an application action.

### Candidate data processing

~~~mermaid
flowchart TD
  A[Authenticated owner upload] --> B[Bounded private validation and local parsing]
  B -->|Invalid| C[Safe error and scratch cleanup]
  B -->|Valid| D[Separate identity and professional fields]
  D --> E[Owner reviews conflicts and evidence]
  E --> F[Approved profile revision and minimal evidence]
  F --> G[Private application and resume revisions]
  G --> H[Isolated rendering and checked private artifacts]
  E --> I[Schedule original and pending data cleanup]
~~~

### Consent and withdrawal

~~~mermaid
flowchart TD
  A[Review provider, purpose and payload] --> B{Explicit scoped consent?}
  B -->|No| C[Manual and deterministic functions]
  B -->|Yes| D[Record timestamp, version and owner]
  D --> E{Still valid at dispatch?}
  E -->|Changed or expired| A
  E -->|Yes| F[Permit only reviewed operation after other gates]
  D --> G[Record withdrawal]
  G --> H[Stop queued work and block later calls]
  H --> I[Restrict in-flight results and reconcile]
  H --> C
~~~

Serialize consent and deletion changes with the final dispatch permission check. Revalidate scope after waiting, on retries and immediately before transmission. A stale queued grant is insufficient. Once sent, a request may be impossible to recall. Attempt supported cancellation and retain only authorized results and necessary financial evidence.

### External AI redaction

~~~mermaid
flowchart TD
  A[Original document] --> B[Local extraction]
  B --> C[Separate personal information]
  C --> D[Minimize and substitute scoped placeholders]
  D --> E{Redaction validated?}
  E -->|Uncertain| P[Pause for review]
  E -->|Yes| F{Current consent and provider gates valid?}
  F -->|No| P
  F -->|Yes| G[Approved AI provider]
  G --> H{Structure, evidence and ownership valid?}
  H -->|No| X[Reject and flag unsupported content]
  H -->|Yes| I[Restore approved personal information locally]
  C --> J[Private identity mapping]
  J --> I
~~~

The mapping is an input to restoration only after response validation. Never transmit the mapping. Recheck account and deletion status before persisting any result.

### Private document retrieval

~~~mermaid
flowchart TD
  A[Browser requests revision or artifact] --> B{Valid session?}
  B -->|No| C[Require sign-in]
  B -->|Yes| D{Owner, parent links, status and deletion checks pass?}
  D -->|No| E[Deny without disclosing existence]
  D -->|Yes| F[Backend authorizes private storage read]
  F --> G[Authenticated stream or short-lived grant]
  G -->|Expired| B
  G -->|Authorized| H[Deliver exact permitted artifact]
~~~

Validate every indirect reference, including evidence and report links. Apply applicable RLS and private bucket controls in addition to backend checks. Enforce the PR12 60-second target and PR09 revocation rules. A browser key or cached grant cannot establish authorization for a fresh request.

### Account deletion and recovery

~~~mermaid
flowchart TD
  A[Request and reauthenticate] --> B[Show dependency and retention impact]
  B --> C{Explicit confirmation?}
  C -->|No| D[No deletion]
  C -->|Yes| E[Revoke sessions, downloads and AI access]
  E --> F[Cancel jobs and invalidate workers]
  F --> G[Erase active data and derivatives]
  G -->|Failure| H[Keep blocked, retry and escalate]
  H --> G
  G -->|Checked| I[Track backup expiry and record evidence]
  I --> J[Replay deletion register on isolated restore]
  J --> K[Verify before restoring access]
  F --> L[Reconcile minimal financial references separately]
~~~

Coordinate cleanup through durable PostgreSQL work records and the existing worker. Persist due times and dependency scope separately from temporary files. Enforce deletion status on reads, writes, recovery and dispatch. Sweep originals, scratch files, checkpoints, expired logs and private objects across restarts. Make retries idempotent and verify absence across stores before recording completion. Keep deletion markers available outside restored snapshots. No late worker may recreate deleted data. Exact records, schedules and provider integrations remain technical work.

## Controlled PDF rendering

~~~mermaid
flowchart TD
  A[Authorized approved revision] --> V{All claims supported?}
  V -->|Yes| T[Restore links and escape trusted template fields]
  T --> C[Isolated Tectonic compilation]
  C --> Q{One page, selectable text and correct links?}
  Q -->|Yes| S[Bind checked PDF and editable source to revision]
  S --> D[Authorize private download]
  V -->|No| F[Block export and explain failure]
  C -->|Compile error| F
  Q -->|No| F
  F --> K[Keep draft and last valid export]
  K --> R[Review fixes and approve any cuts]
  R --> A
~~~

Use approved contacts and supported preferences from the frozen inputs. Compare intended content with extracted text and link targets before release. Never execute user source. Compiler compatibility, deployment isolation and G10 comparison and overflow implementation require further work.

## First demonstration and open contracts

A signed-in user saves and reloads one synthetic project. A second account cannot read it or its artifacts. Render one controlled one-page sample before introducing live AI. See [stage gates](ROADMAP.md).

The [gap register](EXAMPLE.md) remains the reference for G01–G13. In particular, G01–G06 have accepted policies. Their data and API contracts, implementation and runtime evidence remain outstanding. See [decision follow-up](DECISIONS.md) for review ownership. Real data remains disabled pending all release gates.
