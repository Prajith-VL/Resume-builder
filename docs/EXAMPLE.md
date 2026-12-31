# RB-201 · Can a Python project support this internship application?

**Documentation verdict.** The [PRD example](PRD.md) gives 67% estimated coverage after Skip. The candidate meets the graduation condition independently. The source supports building the API, but neither scale nor a user count. The draft contracts cannot yet reproduce the entire approval and export history.

This is a synthetic test case against the [design baseline](../DESIGN.md). “Documented” means a behavior or field appears in a linked draft. “Proposed” identifies a bridge needed to walk through a gap. IDs, wire spellings, sample values and diagram nodes are fixture notation. No table design, owner policy or [D1–D4](DECISIONS.md) is approved here. No application, provider, billing system or compiler ran.

~~~mermaid
flowchart LR
  A["A · Sign in and import"] --> B["B · Approve profile"]
  B --> C["C · Analyze internship"]
  C --> D["D · Match and skip Redis"]
  D --> E["E · Reject invented scale"]
  E --> F["F · Edit and approve"]
  F --> G["G · Check and export"]
  G --> H["H · Reuse updated profile"]
  H --> I["I · Prepare from first resume"]
~~~

## Stage A — Account and import

1. **Authenticate.** Fictional student Mira Quill signs in as `u1`. Derive the owner from the session on every operation. Independent test account `u2` owns none of these records.
2. **Upload.** Supply a 120 KB text PDF `doc1` and optional 1 KB contact source `doc2`. These are descriptions of fixtures only.

Original resume text, with line numbers counted from the name.

~~~text
Mira Quill
mira@example.org
Portfolio
Code
BSc Computer Science, Example Valley College
Expected graduation 2028
Course Catalog API
I built a Python API for the course catalog.
I wrote the course lookup endpoint.
~~~

Optional LaTeX contact text, with the same destinations as the PDF annotations on lines 3 and 4.

~~~tex
\href{https://example.org/mira}{Portfolio}
\href{https://example.com/mira/code}{Code}
~~~

3. **Validate.** Both fixtures are below 5 MB each. Expect type, size, bounded parsing and readable text checks before persistence or AI use. An empty scan gets 422 with instructions to supply a text document. Retain valid inputs. Never execute uploaded source.
4. **Parse.** Read PDF lines and annotations locally. Treat the optional source as text. The synthetic parser misreads the year as 2026 and flags it for review.
5. **Extract contacts.** Retain the email as plain text and both label–destination pairs locally. The assumed support for these two HTTPS links and this syntax needs a field contract.
6. **Identify evidence.** Assign the following locators. A locator points to original text or a link annotation, never to a parser guess.
7. **Review.** Show each value beside its source, including the year discrepancy and full destinations. Neither AI processing nor approval follows automatically from upload.

| Locator | Original location | Value to review |
| --- | --- | --- |
| ev1 | doc1 lines 1–2 | Mira Quill and mira@example.org |
| ev2 | doc1 annotations 3–4 and doc2 lines 1–2 | Portfolio and Code with the two exact URLs above |
| ev3 | doc1 lines 5–6 | Degree, college and expected graduation in 2028 |
| ev4 | doc1 lines 7–8 | Course Catalog API and Python API development |
| ev5 | doc1 line 9 | Authorship of the course lookup endpoint |

## Stage B — Master profile

8. **Correct.** Mira replaces the parser's 2026 with the original 2028. Neither original changes.
9. **Approve facts.** Mira confirms the identity, links, education and both personal contributions in the table below. The fictional candidate has no Redis experience. The system has no Redis evidence and cannot infer a negative fact from silence.
10. **Save.** The documented `POST /profiles/revisions` receives approved facts and contact fields. Expect 201 and `p1` only after commit. Owner reload of this revision needs a read contract.
11. **Preserve sources.** Resolve every fact against the same owner's original evidence. [Fact](DATABASE.md) has a source reference and confirmation status. Structured locators, the approval record and retention of originals need definition.

| Approved fact in p1 | Evidence | Exact scope |
| --- | --- | --- |
| f1 | ev1 | Name and email |
| f2 | ev2 | Both personal link labels and targets |
| f3 | ev3 | BSc Computer Science at Example Valley College, expected graduation 2028 |
| f4 | ev4 | Mira built the Course Catalog API in Python |
| f5 | ev5 | Mira wrote its course lookup endpoint |

## Stage C — Job analysis

12. **Submit.** Paste the following as `POST /jobs`. Expect 201 with `j1`. It is within the 20,000-character limit.

~~~text
Backend Developer Internship
Python is required.
Redis is preferred.
Applicants must graduate in 2028.
~~~

**API pair 1 · Start comparison** after saving the job. The [API](API_SPECIFICATION.md) has no standalone analysis route. This example uses the generation job to coordinate analysis through drafting. Bind `p1` and `j1` on submission, persist before acknowledgment and freeze the later selection at step 24. Mira explicitly consents to this simulated processing. Consent storage remains open.

~~~http
POST /generations
Content-Type: application/json

{"request_id":"req1","profile_revision_id":"p1","job_id":"j1","ai_consent":true}
~~~

~~~http
HTTP/1.1 202 Accepted
Content-Type: application/json

{"generation_id":"g1","status":"queued"}
~~~

13. **Extract.** In `running`, deterministic local analysis `a1` reads the three statements in `j1`. No model call. The role title contributes no requirement.
14. **Classify.** Use the categories below. No unclear items occur in this fixture.
15. **Validate quotes.** Each quoted substring must occur verbatim in the indicated source line before saving the corresponding requirement. Reject a paraphrase as a source quote.
16. **Evaluate eligibility.** Compare the year in `r3` with `p1/f3`. Expected graduation in 2028 satisfies this fixture's condition. A conflicting year would show a separate warning as in [the test plan](TESTING.md).

| Requirement in a1 | j1 line | Exact quote | Classification |
| --- | --- | --- | --- |
| r1 | 2 | Python is required. | Mandatory |
| r2 | 3 | Redis is preferred. | Preferred |
| r3 | 4 | Applicants must graduate in 2028. | Eligibility only |

## Stage D — Matching

17. **Match Python.** `m1` links `r1` to `p1/f4` through `ev4`. Display the original Python sentence.
18. **Check Redis.** `m2` links `r2` to `p1` with no supporting facts. Initially show missing evidence.
19. **Report eligibility.** `m3` links `r3` to `p1/f3` through `ev3`. Show “Satisfied” outside coverage.
20. **Ask.** In `awaiting_answers`, show clarification `q1` for `g1/r2`. “Have you used Redis in a project? If so, what did you do?”
21. **Skip.** Mira selects Skip. Keep `m2` unresolved and Redis in the gap report. No new fact, confirmation or profile revision results.

**API pair 2 · Answer the clarification.** Returning to `running` after the last question is illustrative. The draft specifies an updated status but leaves resumption details open.

~~~http
POST /generations/g1/answers
Content-Type: application/json

{"requirement_id":"r2","skip":true}
~~~

~~~http
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"running"}
~~~

22. **Calculate coverage.** Apply the [proposed weights](SCORING_ENGINE.md) once per distinct scored requirement.

| Match | Weight | Credit before → after Skip | Weighted contribution |
| --- | ---: | --- | ---: |
| m1 Python | 2 | 1 → 1 | 2 |
| m2 Redis | 1 | 0 → 0 | 0 |
| m3 Graduation | Excluded | Satisfied | Excluded |

Profile coverage before and after Skip = 100 × ((2 × 1) + (1 × 0)) ÷ (2 + 1) = 100 × 2/3 = 66.666…%, rounded once to **67%**. A resume showing neither skill scores 100 × 0/3 = 0%. The approved resume showing supported Python scores 67% on the same denominator. Repeating Python adds nothing. Neither measure predicts an employer's decision.

## Stage E — Resume generation

23. **Select.** Course Catalog API ranks first because it is the only project and directly supports mandatory Python. Select `f4` and `f5`. Keep contact and education facts local.
24. **Freeze inputs.** Proposed snapshot for `u1/req1/g1` retains `p1`, `j1`, `a1`, requirements `r1–r3`, matches `m1–m3`, `q1=Skip`, selected fact IDs and the reviewed evidence. Record the scoring, prompt and model versions. [Recovery](ARCHITECTURE.md) calls for exact inputs, but the [Generation fields](DATABASE.md) lack those explicit relationships. Never substitute the latest profile.

25. **Prepare the simulated request.** Check consent again. Remove name, email, links, college, account identifiers and unrelated prose, including any contacts embedded in free text. Pause for review if unsure. Reserve `b1` before drafting. Only the following untrusted data reaches the deterministic writer fixture.

~~~json
{"task":"Draft one supported project bullet","facts":[{"id":"f4","text":"Built a Python API for the course catalog."},{"id":"f5","text":"Wrote the course lookup endpoint."}]}
~~~

26. **Receive a synthetic draft.** The fixed response deliberately tests the [verification step](AI_PIPELINE.md).

~~~json
{"bullets":[{"text":"Built a scalable Python API serving 10,000 users.","fact_ids":["f4"]}]}
~~~

27. **Isolate the unsupported claim.** Label this untrusted candidate `bad1` for the test only. Never save it as an approved claim.
28. **Reject.** Check `v0` finds that `f4` supports development and Python. Neither `ev4` nor `ev5` establishes scalability or 10,000 users. Reject the whole proposed bullet, flag both gaps and block its export. A valid ID alone cannot pass.
29. **Correct.** Show a local, source-backed replacement, “Built a Python API for the course catalog.” Preserve the separate contribution “Wrote the course lookup endpoint.” Save draft `s1` under `g1`. No additional call or silent cut. The two supported sentences retain the original contributions.
30. **Verify.** Check `s1` against the ledger below, including locally restored fields. Only the checked draft becomes available as `ready` via `GET /generations/g1`. Ready does not mean approved for export.

### Hypothetical settlement for g1

All numbers here are hypothetical. Assume only drafting consumes simulated usage. Analysis, local correction, checks and interview fixtures cost zero in this example. These assumptions establish neither billing policy nor feasibility. No prices or latency were measured.

| Event | Pilot spend including prior usage | Open hold | Available from ₹1,500 |
| --- | ---: | ---: | ---: |
| Before g1 | ₹100.00 | ₹0.00 | ₹1,400.00 |
| Reserve maximum b1 | ₹100.00 | ₹3.00 | ₹1,397.00 |
| Settle b1 once with usage us1 | ₹101.20 | ₹0.00 | ₹1,398.80 |

Proposed actual-usage record `us1` links `g1/b1` to fixture model `fake1`, prompt `prompt1`, checkpoint “writer returned”, hypothetical elapsed time 2 s, one attempt, zero retries and simulated charge ₹1.20. Record usage even though verification rejected the wording. Release ₹3.00 − ₹1.20 = ₹1.80. Final availability = ₹1,397.00 + ₹1.80 = ₹1,398.80. Total for this generation including retries = ₹1.20 ≤ ₹3.00. Do not log raw inputs or responses. The second application below is outside this ledger.

## Stage F — Editing and approval

31. **Edit.** Mira changes the first bullet in `s1` to “Built and deployed a Python API for the course catalog.” Show both wordings and save unapproved child `s2`.
32. **Invalidate.** The new wording `c6` starts unchecked. The original `s1/c4` retains its own check. Do not transfer approval.
33. **Re-evaluate.** `v6` checks `c6` against `f4` and rejects “deployed”. The source describes building the API only. Block approval of `s2`.
34. **Resolve.** Mira explicitly removes deployment and chooses “Developed the Course Catalog API in Python.” Create child `s3` of `s2`, recheck `c7` and verify all unchanged content against `p1`.
35. **Approve.** Mira reviews the differences and approves only `s3`. Expect `POST /resumes/revisions` with generation, parent, content and approval to return 201 with the saved ID. Any subsequent edit requires new checks.

### Claim ledger and evidence relationships

Each cell gives claim/check. Repeated wording receives distinct IDs per saved revision to respect the draft Claim → ResumeRevision relationship. The identities of verification records are proposed. A dash denotes a replaced sentence.

| Content | Fact → evidence | s1 | s2 | s3 | Expected verdict |
| --- | --- | --- | --- | --- | --- |
| Identity and email | f1 → ev1 | c1/v1 | c8/v8 | c12/v12 | Supported |
| Both contact links | f2 → ev2 | c2/v2 | c9/v9 | c13/v13 | Exact labels and destinations |
| Degree, college and year | f3 → ev3 | c3/v3 | c10/v10 | c14/v14 | Supported |
| Project title and original build sentence | f4 → ev4 | c4/v4 | — | — | Supported |
| Project title and deployment edit | f4 → ev4 | — | c6/v6 | — | Reject deployment |
| Project title and final development sentence | f4 → ev4 | — | — | c7/v7 | Supported |
| Course lookup contribution | f5 → ev5 | c5/v5 | c11/v11 | c15/v15 | Supported |

In both relationship diagrams, solid arrows use links named in [the data model](DATABASE.md). Dotted arrows require a proposed record or binding. These diagrams show selected relationships, not a physical schema.

~~~mermaid
flowchart LR
  doc1 -.-> ev4
  ev4 -.-> f4
  f4 --> c4
  f4 --> c6
  f4 --> c7
  f4 -.-> bad1
  bad1 -.-> v0["v0 · reject scale and count"]
  c4 -.-> v4["v4 · supported"]
  c6 -.-> v6["v6 · reject deployment"]
  c7 -.-> v7["v7 · supported"]
~~~

### Entity relationships for generation and revisions

~~~mermaid
erDiagram
  USER ||--o{ PROFILE_REVISION : owns
  PROFILE_REVISION ||--o{ FACT : contains
  JOB_DESCRIPTION ||--o{ REQUIREMENT : contains
  REQUIREMENT ||--o{ MATCH : has
  PROFILE_REVISION ||--o{ MATCH : supplies
  JOB_DESCRIPTION ||..o{ ANALYSIS : scopes
  ANALYSIS ||..o{ MATCH : groups
  ANALYSIS ||..o{ GENERATION : informs
  PROFILE_REVISION ||..o{ GENERATION : freezes
  GENERATION ||..o{ CLARIFICATION : records
  GENERATION ||..o{ RESERVATION : reserves
  RESERVATION ||..o{ USAGE : settles
  GENERATION ||--o{ RESUME_REVISION : produces
  RESUME_REVISION o|--o{ RESUME_REVISION : parents
  RESUME_REVISION ||--o{ CLAIM : contains
  RESUME_REVISION ||--o{ EXPORT : yields
  RESUME_REVISION ||..o{ PREPARATION : grounds
~~~

Mermaid ER line styles also encode identifying and non-identifying relationships. Here they are a visual key for contract coverage only. Cardinalities illustrate the fixture. Owner checks apply to every private object even where omitted for readability.

## Stage G — Export plan

36. **Prepare.** Submit `s3` to `POST /exports`. Recheck ownership, approval and all five final ledger entries. Merge `p1` contacts locally, escape text and use a trusted template in isolation without network or shell execution. Never compile the uploaded source. This is an expected plan only.
37. **Define the page.** Require exactly one page containing the following visible text in reading order. No clipped lines, invisible keywords, unsupported suggestions or learning advice.

~~~text
Mira Quill
mira@example.org
Portfolio
Code
BSc Computer Science, Example Valley College
Expected graduation 2028
Course Catalog API
Developed the Course Catalog API in Python.
Wrote the course lookup endpoint.
~~~

38. **Check selectable text.** Require text selection and extraction from every row, including the year and both link labels. A page image alone fails.
39. **Check destinations.** Compare PDF annotations and editable source targets to `ev2`. Portfolio must target `https://example.org/mira` and Code must target `https://example.com/mira/code`. No external site request is needed.
40. **Compare.** Compare the extracted text to step 37 and the ordered content of `s3`. For this fixture collapse layout whitespace only. Flag any missing, additional or altered wording. Validate URLs separately. On overflow show proposed cuts for approval and recheck the resulting revision.
41. **Bind artifacts.** Only after passing all checks expect 201 with export `x1` for `s3`. Its private file keys identify `pdf1` and editable `tex1`. Keep the validation result with that export. A failed attempt publishes neither artifact.
42. **Download privately.** Expect authenticated `u1` to retrieve either checked artifact for `x1`. Require a fresh ownership check. No session gives 401, `u2` or an unknown object gives 404. The download route is missing.

~~~mermaid
flowchart TD
  S["Approved revision"] --> V{"Owner and evidence valid?"}
  V -->|No access| N["Deny access"]
  V -->|Unsupported| F["Block publication and show issue"]
  V -->|Yes| R["Prepare source and isolated PDF"]
  R --> Q{"Compilation, page, text and links pass?"}
  Q -->|Yes| X["Bind private pair to exact revision"]
  X --> D["Check owner on download"]
  Q -->|No| F
  F --> K["Keep draft and previous valid export"]
  K --> U["Review fixes and approve any cuts"]
  U --> S
~~~

## Stage H — Historical consistency

43. **Update.** Later Mira corrects the master profile's project description to “I developed the Course Catalog API in Python.” The same `ev4` supports this wording.
44. **Save anew.** After review, create `p2` with `f6` replacing `f4` and `f7, f8, f9, f10` copying the contents of `f1, f2, f3, f5` respectively. All five use their original evidence locators. No old Fact changes its profile.
45. **Compare history.** Expect `s1 → s2 → s3` still under `g1/p1/j1`. Reopening `x1` must return the same `pdf1` and `tex1` bytes without regenerating from `p2`.
46. **Reproduce evidence.** Resolve `x1 → s3 → c7 → f4 → ev4 → doc1` and `c7 → v7` while retained. Never substitute `f6`. Deletion, backup and dependent export behavior require owner policy.
47. **Reuse.** For a second application paste the same three requirements under a new “Backend Engineering Internship” heading as `j2`. Select `p2` without uploading anything again. With separate consent and budget checks, `req2` starts `g2`. Repeat the deterministic comparison and Skip. Expect a new draft `s4` using `f6` and `f10`, with no parent in the first application's history. No second export is required for this check.

## Stage I — Interview preparation

48. **Ground questions.** Select the first approved revision `s3` explicitly, even after `s4` exists. Synthetic preparation `i1` asks “How did you structure the Course Catalog API in Python?” (`c7`) and “How did your course lookup endpoint handle a lookup?” (`c15`). Neither question presumes deployment or traffic.
49. **Recommend practice.** From `j1/r2` and unresolved `m2`, suggest learning Redis by trying a cache for course lookups in a separate practice project. Compare cache hits and misses.
50. **Separate outputs.** Display that suggestion only in preparation and gaps. It creates no approved experience. Neither `s3` nor `x1` changes.

## Alternative failure scenarios

“Partial” means the cited document covers only part of the expected result. Unspecified remedies are proposed test expectations. Gap IDs refer to the register below.

| Trigger | Expected behavior | Required invariant | Supporting document | Existing coverage | Missing decision or contract |
| --- | --- | --- | --- | --- | --- |
| PDF and optional source disagree on Portfolio | Show both destinations and ask Mira to resolve | No silent replacement | [Profile boundary](ARCHITECTURE.md) | Partial | G07 conflict approval |
| Claim cites a missing or foreign fact | Reject reference before saving or displaying private content | Only owned evidence from frozen inputs | [Ownership](DATABASE.md) | Partial | G01 lookup and validation |
| Writer invents 10,000 users | Reject bad1 and identify scale and count | No unsupported number reaches export | [Step 5](AI_PIPELINE.md) | Documented outcome | G01 semantic checks |
| Writer adds Redis after Skip | Keep it in gaps, remove from eligible draft | No fact from job wording | [R5](PRD.md) | Documented outcome | G01 claim checks |
| Edit an approved sentence in a new child | Clear child verification, recheck before approval | Original revision remains intact | [Editor](ARCHITECTURE.md) | Partial | G01 binding, G09 edit contract |
| Replay req1 while running | Return g1 once, no second b1. Changed inputs under req1 give 409 | One run and reservation per identical request | [Statuses](API_SPECIFICATION.md) | Partial | G04 atomic replay |
| Process stops after checkpoint | Resume validated work or expose failure | No lost acknowledged job or duplicate charge | [Recovery](ARCHITECTURE.md) | Partial | G04 recovery ownership |
| Response lost after possible charge | Proposed hold pending reconciliation before another paid attempt | Never assume a free retry | [Cost](../DESIGN.md) | Unknown outcome unspecified | G05 settlement, G04 retry |
| Insufficient budget for reservation | Return 429, retain editing and previous exports | No unreserved call | [Errors](API_SPECIFICATION.md), [Cost](../DESIGN.md) | Partial | G05 reservation scope |
| Email remains in a project sentence | Pause locally for review | No personal contact sent | [Redaction](SECURITY.md) | Partial | G06 review rules |
| PDF spans two pages | Block with 422, offer specific cuts for approval | No silent deletion | [R7](PRD.md) | Partial | G10 refusal path |
| Compilation fails or Code target changes | Report failed check, retain draft and prior valid pair | No partial publication | [Failure modes](../DESIGN.md) | Documented outcome | G10 artifact recovery |
| Two tabs edit s3 | Proposed stale-parent warning and explicit comparison | No silent overwrite | [R6](PRD.md) | Concurrent edits unspecified | G09 conflict semantics |
| u2 requests pdf1 | Return 404 without file or metadata | Authorize each download | [Authentication](API_SPECIFICATION.md) | Partial | G03 download contract |
| Delete p1 while x1 and p2 share evidence | Show dependencies and apply agreed deletion policy once defined | No silent rebinding or retention beyond policy | [Deletion](SECURITY.md) | Policy pending | G06 derived records and backups |
| Database unavailable on save | Return 503, show unsaved form, retain tab values for retry | No false acknowledgment | [Failure modes](../DESIGN.md) | Documented outcome | G03 reload and retry contract |
| Two consecutive AI timeouts | At the hypothetical 30 s limit retry once within budget if safe, then fail with checkpoint retry | No unlimited retries | [Failure modes](../DESIGN.md), [Workflow](AI_PIPELINE.md) | Partial | G04 retry unit, G05 uncertain charge |

## Acceptance traceability

Statuses describe documentation coverage for the stated condition. **Pass by documented contract** means the expected outcome follows directly from a written rule. **Proposed behavior** relies on a draft choice. **Blocked by missing contract** indicates an absent interface or binding. **Requires product owner decision** identifies an open policy. **Requires future implementation testing** means observation is essential. All rows still require runtime tests.

| PRD | Steps | Expected input | Expected output | Acceptance condition | Supporting documentation | Missing contract | Validation status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | 1, 10–11, 42, 47 | u1 session, p1, u2 control | Private saved profile | Owner reloads, u2 denied, failed save stays unsaved | [R1](PRD.md), [Tests](TESTING.md) | G03 reads and session | Blocked by missing contract |
| R2 | 2–11 | doc1 and doc2 | Corrected p1 | Approve 2028 and both targets, reject empty scan before AI | [R2](PRD.md), [Security](SECURITY.md) | G07 import and review | Blocked by missing contract |
| R3 | 12–16 | j1, p1 | a1 with r1–r3 | All three quotes exact, year separate. Also test unclear text and a conflicting year | [R3](PRD.md), [Analysis](ARCHITECTURE.md) | G08 analysis shape | Proposed behavior |
| R4 | 17–22 | f4, no Redis fact, q1 Skip | m1 supported, m2 unresolved, m3 satisfied | Skip gives no credit or new fact. Under D4 coverage stays 67% | [Answers](API_SPECIFICATION.md), [Scoring](SCORING_ENGINE.md) | G02 non-skip persistence, G08 weights | Pass by documented contract for Skip |
| R5 | 23–30 | f4, f5 and bad1 | Supported s1 with rationale | Reject both unsupported assertions before publishing a draft | [R5](PRD.md), [Verification](AI_PIPELINE.md) | G01 verification, G08 selection | Blocked by missing contract |
| R6 | 31–35, 43–47 | s1, deployment edit, p2 | s2 blocked, s3 approved, s4 independent | Invalidate changed wording and preserve original evidence while retained | [R6](PRD.md), [Recovery](ARCHITECTURE.md) | G06 retention, G09 history | Requires product owner decision on deletion |
| R7 | 36–42, 45 | Approved s3 | x1 with pdf1 and tex1 | One selectable page, matching content and links, block faulty pair | [R7](PRD.md), [Release checks](TESTING.md) | G03 download, G10 checks | Requires future implementation testing |
| R8 | 48–50 | s3, m2 after p2 | i1 and separate practice action | Both questions cite first revision, no Redis claim enters export | [R8](PRD.md), [Step 6](AI_PIPELINE.md) | G11 preparation binding | Blocked by missing contract |

## Contract gap register

Prior audit references use its P0, cross-document C and failure F identifiers. P0 is critical, P1 high, P2 medium and P3 low. Owner approval applies to the proposed policy or product choice. Technical details marked “No” still require review. All resolutions remain proposals.

| Gap ID | Priority | Missing contract and prior audit | Stage | Relevant document | Proposed resolution | Owner approval required? |
| --- | --- | --- | --- | --- | --- | --- |
| G01 | P0 | Source locators, confirmations and semantic checks bound to exact wording (P0-01, C03) | A, B, E–G | [Fact and Claim](DATABASE.md), [Step 5](AI_PIPELINE.md) | Validate owner, source span and each assertion, including numbers and ownership. Record confirmation scope, reject uncertain support and invalidate edited checks | Yes, acceptable confirmation |
| G02 | P0 | Answer history and effect on reusable facts (P0-03, C02) | B, D, E | [R4](PRD.md), [Answers](API_SPECIFICATION.md) | Bind answer or Skip to the generation and requirement. Decide when a confirmed answer creates a profile revision | Yes |
| G03 | P0 | Incomplete authenticated read, reuse and private delivery operations (P0-04, C10) | A, B, G, H | [Routes](API_SPECIFICATION.md), [Security](SECURITY.md) | Specify session handling, owner-scoped reads, object checks, previous export lookup, downloads and errors | No |
| G04 | P0 | Job snapshot, replay and durable recovery (P0-02, P0-05, C01, C05, C13) | C–H | [Recovery](ARCHITECTURE.md), [Generation](DATABASE.md) | Bind original inputs and validated checkpoints, define status transitions, fingerprint, atomic deduplication, worker recovery and retry scope | Yes, D1 and retry scope |
| G05 | P0 | Billable unit and reservation lifecycle (P0-05, C08, C11, F05) | C–F, I | [Cost](../DESIGN.md), [Workflow](AI_PIPELINE.md) | Define included stages, holds, actual usage, unknown charges, retries, month boundaries and editing during exhaustion | Yes |
| G06 | P0 | Consent, redaction, provider retention and deletion across shared history (P0-06, F11, F15) | A–I | [Privacy](SECURITY.md), [Decisions](DECISIONS.md) | Define permitted payloads, review, consent evidence, provider and hosting constraints, deletion of originals, copies and backups | Yes, including D3 before live use |
| G07 | P1 | Import and conflict review interface (P0-04, F03) | A, B | [R2](PRD.md), [Profile](ARCHITECTURE.md) | Specify upload and parse responses, supported fields, resource limits, conflicting targets and correction approval | Yes, supported inputs and conflict policy |
| G08 | P1 | Analysis, project selection and score reproducibility (C09) | C–E, H | [Scoring](SCORING_ENGINE.md), [Workflow](AI_PIPELINE.md) | Define requirement spans, eligibility states, partial matches, selection ties, versioned writer schema and visible resume evidence | Yes, D4 and ranking rules |
| G09 | P1 | Revision comparison, restoration and concurrent edits (C06, C07, F08) | F, H | [R6](PRD.md), [Routes](API_SPECIFICATION.md) | Specify immutable parents, stale save response, restoration and revision-specific approval payloads | Yes, conflict and restore experience |
| G10 | P1 | Rendering and artifact acceptance (C10, F09, F14) | G | [Export](ARCHITECTURE.md), [Tests](TESTING.md) | Agree supported template and URLs, comparison normalization, overflow refusal and atomic publication with cleanup | Yes, D2 and overflow behavior |
| G11 | P1 | Version-specific interview preparation (R8) | I | [R8](PRD.md), [Routes](API_SPECIFICATION.md) | Define preparation request and response referencing the approved revision, claims and separate gaps | No |
| G12 | P2 | Operational measurement fields (C08) | C–E | [Release checklist](TESTING.md) | Define privacy-safe timing, queue and usage observations with workload and failure counts before evaluating pilot targets | No |
| G13 | P3 | Library display labels for historical versions (C14) | H | [Library](DESIGN_SYSTEM.md) | Document which job title and revision save time identify the reopened version | No |
