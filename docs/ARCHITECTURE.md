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
| 6. Matching and scoring | Compare approved facts, surface clarifications and calculate profile and resume coverage separately | Keep eligibility separate. Skip remains unresolved. Only D4 weights are settled |
| 7. Resume generation | Explain project selection and draft editable wording using relevant evidence IDs | Cannot approve claims or publish files |
| 8. Claim verification | Check wording, ownership, quantities and dates against evidence. Flag unsupported additions | A valid reference alone cannot establish support |
| 9. Resume revision management | Show changes, preserve history and source profile, invalidate affected checks after edits and record approval | Do not silently overwrite or cut content |
| 10. Document rendering | Prepare trusted source, coordinate isolated compilation and check the artifact pair | Publish only checked output for the approved revision |
| 11. Interview preparation | Ground questions in the selected saved version and recommend practice for gaps | Never insert recommendations into resume content |
| 12. Generation coordination and cost management | Bind requests to inputs, deduplicate, checkpoint, recover, enforce consent, redaction and budget gates, and account for usage | No paid call without reservation. Detailed recovery and settlement remain open |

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

### Recovery

Persist before acknowledgment. Identical retries by the same owner and request ID reuse the existing job without another charge. Bind exact input revisions and checkpoint validated work. Preserve [timeout, database failure and budget behavior](../DESIGN.md) across restarts. Editing and earlier exports remain available on budget exhaustion. Dedicated queues are deferred. Durable job execution is required. Claiming interrupted work, replay, retry scope and uncertain charges remain G04–G05.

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

Use approved contacts and supported preferences from the frozen inputs. Compare intended content with extracted text and link targets before release. Never execute user source. Compiler compatibility, deployment isolation and the G10 comparison and overflow rules require further work.

## First demonstration and open contracts

A signed-in user saves and reloads one synthetic project. A second account cannot read it or its artifacts. Render one controlled one-page sample before introducing live AI. See [stage gates](ROADMAP.md).

The [gap register](EXAMPLE.md) remains the reference for G01–G13. In particular, evidence and confirmation (G01), answer persistence (G02), private access (G03), recovery and accounting (G04–G05) and privacy and deletion (G06) remain unresolved. See [decision follow-up](DECISIONS.md) for review ownership. No real candidate data until privacy decisions and controls are complete.
