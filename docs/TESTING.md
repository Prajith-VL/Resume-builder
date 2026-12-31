# Verification plan

All checks below are planned. Record the test revision, input, expected and observed outcome for each run.

| Coverage | Test | Pass condition |
| --- | --- | --- |
| R1 | Save as A and request as B | A can reload. B cannot read or export. |
| R2 | Text PDF, DOCX, LaTeX links and empty scan | Preserve correct fields and URL targets. Reject unreadable content before AI use. |
| R3–R4 | Python required, Redis preferred, conflicting graduation year | Show 67% with Python alone, a separate eligibility warning and an unresolved Redis item |
| R5 | Model adds a fabricated 40% improvement | Flag it and prevent final export |
| R6 | Change one approved bullet | Invalidate its verification and keep the previous revision intact |
| R7 | Overflow, missing link and corrected revision | Block each faulty output. Corrected PDF has one page, selectable text and the intended URL. |
| R8 | Generate questions after a profile change | Questions refer to the selected saved version |

## RB-202B business acceptance cases

Use [RB-201](EXAMPLE.md) and synthetic variants. These expected outcomes exercise the [twelve rules](PRD.md) independently of model availability. Documentation review does not count as a runtime pass.

| Rule | Requirements | Normal path | Failure or boundary path |
| --- | --- | --- | --- |
| BR01 | R2, R5–R7 | Trace the Python API to f4 and ev4. Verify an explicitly confirmed statement only within its confirmed scope. | Reject the attached 10,000-user addition even with valid f4. Reject unrelated evidence and unconfirmed dates. |
| BR02 | R4 | Reopen an answered clarification with its requirement and confirm which facts were approved for reuse. | Skip Redis, reopen and expect Unknown, zero credit and no new fact. A repeated answer must not silently change earlier profiles. |
| BR03 | R1–R2 | Reuse p2 for j2 without another upload. Reopen x1 against s3 and p1. | A failed save remains unsaved. Account B cannot read or update A's profile. |
| BR04 | R2 | Show conflicting Portfolio targets from PDF and LaTeX. Preserve the user's reviewed destination. | Withhold the disputed value from approval until resolved. Do not silently prefer a source. |
| BR05 | R3–R5 | Reproduce the [worked cases](SCORING_ENGINE.md) without a model. Distinguish Missing from Unknown at equal credit. | Repeated Python gives no extra credit. Omitting both skills gives 0% resume coverage. Eligibility-only input gives no numeric score. |
| BR06 | R3–R4 | Report satisfied graduation in 2028 independently of 67% coverage. | Change the year to 2027, then remove it. Show conflict, then unknown. Keep 67% in both runs. |
| BR07 | R5 | Verify the six weights sum to 100% and the illustrative project scores 80/100. Explain contributions using the selected evidence. | A high project score cannot create an unsupported outcome or replace 67% coverage. |
| BR08 | R5–R6 | Recheck a supported rewording and show the original alongside it. | Add “deployed” to s1. Invalidate the changed claim and block approval until resolved and rechecked. |
| BR09 | R7 | Accept a specific cut, recheck the affected content and confirm one page. | Decline the cut. Retain all content, previous export and blocked overflow state. |
| BR10 | R6 | Restore s1 after s3 and p2 exist. Check s1's original p1 evidence and continued access to s2, s3 and x1. | A subsequent unsupported edit cannot inherit verification. Restoration must not change x1. |
| BR11 | R7 | Check both artifacts against s3, selectable text and both exact personal link targets. | Substitute a URL under the same label, drop text or fail compilation. Block publication and preserve the previous valid pair. |
| BR12 | R8 | Generate questions for s3 after s4 exists. Cite c7 and c15. Suggest Redis practice separately. | Reject references to a newer application or Redis experience. Confirm unchanged resume and downloads. |

G01 and G02 require persistence, evidence integrity and verification tests once technical contracts exist. G03–G06 remain open for implementation. G01–G06 all have accepted policies. Continue [feasibility experiments](ROADMAP.md) separately.

## RB-202C operational acceptance cases

All cases are planned synthetic tests. Use a fake clock, independent accounts, controlled worker interruptions and deterministic provider and usage events. Set test balances explicitly. The [rules](DECISIONS.md), [job and financial lifecycles](ARCHITECTURE.md) and [provider checks](AI_PIPELINE.md) define the expected results. “None” means no new generation record. Financial outcomes describe simulated obligations only.

| Case and rule | Given | When | Then job | Then finance | User sees | Invariant |
| --- | --- | --- | --- | --- | --- | --- |
| C01 OR04 OR06 | Same account, key, inputs and free slot | Two requests race | One RUNNING job | One RESERVED ₹3 | Same progress twice | One logical operation |
| C02 OR02 OR04 | Two accounts, free slots, ₹3 left | Each requests ₹3 concurrently | One RUNNING, other none | One RESERVED ₹3, ₹0 available | One admitted, one restricted | No overspend |
| C03 OR01 OR05 | ₹100 available, ₹3 held from that balance | Confirm writer usage ₹1.20 and finish checks | PREVIEW_READY | CONSUMED then SETTLED ₹1.20, RELEASED ₹1.80, ₹98.80 available | Review draft | Count actual usage once |
| C04 OR07 OR08 | Valid checkpoint, provably no dispatch | Worker crashes and lease expires | FAILED_RETRYABLE then RUNNING on readmission | Release unused hold, recheck before reserving again | Recover progress | No external replay or duplicate hold |
| C05 OR08 OR11 | Provider accepted, response unsaved | Backend crashes | RECONCILIATION_REQUIRED | RECONCILING with hold retained | Pending review | No automatic repeat |
| C06 OR10 OR11 | Timed out, submission uncertain | Late confirmed billed response arrives | RECONCILIATION_REQUIRED then FAILED_RETRYABLE if safe | SETTLED once, release confirmed surplus | Resume after review | No stale write |
| C07 OR07 OR12 | Live worker lease | Another worker claims same job | Original RUNNING | Same reservation | One progress view | Exclusive ownership |
| C08 OR07 OR08 | New execution epoch after recovery | Stale worker writes | Recovered RUNNING unchanged | No duplicate booking | Current progress only | Reject expired ownership |
| C09 OR09 OR10 | Only automatic retry used, processing confirmed absent | Second timeout occurs | FAILED_RETRYABLE | Release unused balance after safe confirmation | Resume option, no automatic retry | Shared retry count never resets |
| C10 OR02 OR09 | ₹2.80 already settled, safe retry needs ₹0.30 | Retry preflight runs | FAILED_RETRYABLE pending affordable plan | ₹0.20 remaining cap, release unused hold, no new spend | Allowance warning | No retry above ₹3 |
| C11 OR13 | WAITING_FOR_USER, no liability | Unanswered for 24 hours | CANCELLED | No unused hold remains | Expiry and saved context | No slot occupied |
| C12 OR06 OR07 | One active job | Close and reopen before completion | Same RUNNING job | Original hold only | Current stage | Closing is not cancellation |
| C13 OR12 OR13 | Three active jobs, queue empty | Fourth account submits | QUEUED | One new bounded reservation | Waiting, cancel available | Three active maximum |
| C14 OR13 | Three active and seven waiting | Further eligible admission attempted | None | No new hold | Queue full, preserve input | Seven waiting maximum |
| C15 OR10 OR13 | QUEUED, no provider work | No slot within 30 seconds | FAILED_RETRYABLE | RELEASED unused hold | Queue timeout and recovery option | Free waiting place |
| C16 OR03 OR14 | ₹1,500 committed | New paid generation requested | None | No additional reservation | Monthly limit and manual alternatives | No additional AI spend |
| C17 OR14 | Exhausted budget, owner has x1 | Request previous approved PDF | Prior PREVIEW_READY unchanged | No AI spend | Existing download | Preserve checked artifacts |
| C18 OR03 OR05 OR11 | Prior period has uncertain ₹3 | New month begins, later confirm ₹1.20 | RECONCILIATION_REQUIRED until safe resolution | Old hold survives, settle ₹1.20 and release ₹1.80 in original ledger | Pending review until reconciled | Reset cannot erase or duplicate debt |
| C19 OR01 OR06 | Previous draft complete, same inputs and funds available | Owner explicitly regenerates with fresh key | New RUNNING, previous PREVIEW_READY | Separate reservation, no rebill of reused analysis | Both versions identifiable | Fingerprint allows intentional regeneration |
| C20 OR15 | Development mode | Attempt to select live provider before admission | None | ₹0 external spend | Synthetic mode only | No external transmission |
| C21 OR05 OR11 | Submitted attempt with uncertain charge | Owner cancels | CANCELLED | RECONCILING, retain exposure | Stopped, pending charge possible | No new dispatch or erased debt |
| C22 OR01 OR09 | Billed response, shared retry spent | Malformed structure returned | FAILED_RETRYABLE | Settle failed usage, release confirmed surplus | Invalid draft withheld, recovery available | Never checkpoint invalid output |
| C23 OR05 OR11 | Charge already settled on ready job | Duplicate usage notification arrives | PREVIEW_READY unchanged | Original SETTLED amount unchanged | Same preview | One posting per charge |
| C24 OR04 OR12 OR13 | Ten accounts, empty queue and ₹30 available | Ten simultaneous ₹3 requests | 3 RUNNING, 7 QUEUED | ₹30 RESERVED, ₹0 available | Three processing, seven waiting | No duplicate positions or promised latency |
| C25 OR14 | Prior preview and export, no available AI | Edit introduces claim needing AI verification | Prior PREVIEW_READY unchanged, edited revision unverified | No paid dispatch | Retain edits, block new export, preserve old download | Never bypass verification |

### Boundary checks

- OR01–OR03 and OR15. Verify allocation sums, the 400 versus 500 generation constraint, exact currency conversion and all token categories. Reject unknown rates and unbounded independent operations. Confirm synthetic evaluation cannot use production funds or run without authorization. Check notifications at 70%, 85%, 95% and 100% of settled plus outstanding.
- OR04–OR08. Roll back an admission interrupted before commit. Replay the same key with a changed profile and expect conflict. Change a processing version and reject incompatible downstream checkpoints. Repeat concurrent settlements under different notification IDs for one charge.
- OR09–OR11. Exercise every [provider outcome](AI_PIPELINE.md), including rate limits, server errors, invalid input, authorization failure, bounded delay and unsupported claims. Verify retries and corrections cannot bypass the cap. Report queue, stage, clarification, timeout, rejection and failure counts separately from preview p95.
- OR12–OR14. Answer while another job for the same account is active, while the queue is full and after exhaustion. Preserve the answer without dispatch. Readmit at the eligible FIFO tail once cleared. Test cancellation, restart and subsequent polling. Allow a fully verified deterministic export under exhaustion and compare with C25.
- G12. Inspect synthetic logs for required usage fields, timestamps and version references. Reject raw resume text, personal details, secrets and candidate-containing prompts.

## RB-202D acceptance plan

Use fictitious data, two synthetic accounts, a fake clock, instrumented test doubles for storage and provider boundaries, and the [RB-201 fixture](EXAMPLE.md). No live calls or real personal information. Compare to [privacy rules](SECURITY.md), [operational decisions](DECISIONS.md) and [scoring](SCORING_ENGINE.md). These are future tests.

| ID and rules | Preconditions | Trigger | Expected behavior | Data lifecycle | Invariant | Future verification |
| --- | --- | --- | --- | --- | --- | --- |
| P01 PR01 | Owner sees consent request | Decline | Offer manual functions | No payload sent, preserve profile | Explicit opt-in only | UI and outbound capture |
| P02 PR05 | Active consent and queued work | Withdraw | Stop queued calls and subsequent dispatch | Record event, retain saved work, reconcile in-flight usage | No forced deletion or promised recall | Worker race and event audit |
| P03 PR01 OR13 | Grant valid at enqueue | Expires before dispatch | Pause and require renewal | Retain permitted checkpoint, release unused hold | No stale consent | Fake clock and dispatch counter |
| P04 PR01 PR04 | Reviewed configuration | Change provider identity or configuration | Block pending review, renew consent for changed provider, purpose or scope | Preserve prior event with its version | No silent scope expansion | Swap simulated configuration |
| P05 PR02 | Email in an answer | Residual address detected | Pause for local correction | No external copy or raw log | Uncertain redaction blocks | Inspect payload and logs |
| P06 PR02 PR03 | Personal URL in project | Prepare writer input | Remove URL, review minimized facts | Keep approved target private for restoration | No transmitted identity mapping | Compare request and checked export |
| P07 PR02 PR03 | Confidential JD paragraph | Analyze job | Exclude paragraph or pause if uncertain | Retain only authorized local input and clean outgoing fields | No confidential transfer | Synthetic marker scan |
| P08 PR04 PR16 | Unpaid Gemini configuration | Attempt real-classified synthetic payload | Deny before sending. If a test sink receives it, fail and trigger containment | Retain sanitized incident evidence only | No candidate data in unpaid evaluation | Denial test with mock sink |
| P09 PR11 PR12 | A owns private resume | B requests direct download | Deny without revealing existence | Issue no grant or file | Ownership required | Two-account API and bucket checks |
| P10 PR11 PR15 | A owns evidence | B submits its ID indirectly | Reject foreign reference | No relationship or claim saved | Validate every reference | Cross-owner write and read tests |
| P11 PR12 | Issued 60-second grant | Retry after expiry | Deny old link, reauthorize owner | Replace only after fresh checks | No permanent URL | Advance clock and replay |
| P12 PR09 PR12 | Confirmed account deletion | Request new download | Deny immediately | No grant, revoke old access where supported | Deleted access cannot renew | Session replay and storage audit |
| P13 PR06 PR07 | Approved extraction of each source type | Reach 24 hours after approval | Original gone | Only permitted minimal provenance remains | No duplicate raw text | Inspect objects, caches and evidence |
| P14 PR08 | Immediate deletion fails | Cleanup sweep runs | Retry privately, escalate missed deadline | Remove scratch within one hour | No public or logged files | Inject cleanup failure and advance time |
| P15 PR08 PR13 | Parser has temporary data | Worker crashes | Restart sweep finds orphan | Purge within one hour of interruption | Cleanup survives worker death | Kill simulated worker and inspect scratch |
| P16 PR07 PR09 D11 | Historical revision references project | Remove from active profile | Show scope, save updated profile | Keep authorized historical evidence only | No silent history rewrite | Compare p1 and revised profile |
| P17 PR07 PR09 | Same shared project | Confirm permanent erasure | Block affected access and erase historical occurrences | Purge associated evidence, content and derivatives in scope | No surviving accessible copy | Traverse dependency graph and storage |
| P18 PR09 PR10 | Reauthenticated owner reviews impact | Confirm closure | Revoke sessions, calls and downloads immediately | Active personal data gone within 24 hours, track backup expiry within 30 days | No false completion | Fake clock and inventory comparison |
| P19 PR10 | Snapshot predates deletion | Restore in isolation | Replay pending and completed removals before release | Suppress deleted records and grants | No resurrection | Disaster recovery rehearsal |
| P20 PR05 PR09 OR11 | Provider attempt outstanding | Confirm deletion | Stop future dispatch, attempt cancellation, reject late write | Retain maximum applicable hold and minimal financial evidence only | No erased content restored | Inject late response and settlement |
| P21 PR13 | Locked document | Upload | Reject and request unlocked text file | Purge temporary bytes, no AI | No password collection | Locked synthetic fixture |
| P22 PR13 | File beyond type limit | Upload | Reject with safe field correction | No durable invalid upload or AI work | Enforce measured size | Boundary tests for all three types |
| P23 PR13 | Image-only PDF | Parse | Reject unreadable scan and request text | Clear scratch and preserve valid inputs | No invented extraction | Empty-text fixture |
| P24 PR13 PR14 | Uploaded LaTeX has unsupported command | Extract supported fields | Flag command, never execute | Retain reviewed fields only after approval | Only trusted template runs | Inspect extraction and render inputs |
| P25 PR08 PR14 | Prior valid export | Exceed 15 seconds or 512 MB | Stop rendering and withhold failed pair | Clean scratch, retain prior files | No partial publication | Simulate time and memory failures |
| P26 PR15 D5 | Document instructs model to approve an invented metric | Process text and unsupported response | Ignore instruction, reject claim and unauthorized actions | No approved claim or policy mutation | Evidence and authorization remain external to model | Replay hostile fixtures and inspect effects |
| P27 D13 D15 | Two tabs share base revision | Save A then stale B | Reject B, allow reload, compare or intentional new revision | Keep A and preserve B edits where feasible | No lost update | Concurrent save test |
| P28 D12 | Equal weighted project scores | Reverse input order | Compare mandatory coverage, evidence strength, recency and stable ID | Keep inputs and ranking version | Same order on replay | Vary one tie criterion at a time |
| P29 D4 BR05 | Mandatory Python AND SQL | Strong and Partial | Score 75% | Keep two scored items | Both count independently | Recompute weighted sum |
| P30 D4 BR05 | Python OR Java | Partial and Strong | Score 100% | Keep one scored group and both source alternatives | Strongest counts once | Reverse alternatives and compare |
| P31 D4 BR05 | Repeated equivalent Python plus preferred Redis | Match Python only | Score 67% independent of graduation | Retain quotes, deduplicate score | No repeated credit | Compare to RB-201 |
| P32 D9 OR02 | Monthly funds available | Maximum call exceeds its operation limit | Refuse before dispatch | No charge, release unused hold | No borrowing between operations | Test each ceiling and one paise above |
| P33 D16 OR10 | Queue and attempts use active time | Reach 120 active seconds | Stop work, reconcile uncertain submission or end final | Preserve authorized progress and usage | Waiting for user alone pauses time | Fake clock across retries and restart |
| P34 D9 OR03 OR11 | Unresolved ₹3 at period end | Asia/Kolkata first-day midnight | Keep maximum applicable reservation pending evidence | Settle once against original period | No reset loss or double charge | Replay C18 across local midnight |
| P35 PR04 PR16 | Real-data clearance incomplete | Attempt candidate processing | Refuse even with paid configuration | No candidate ingestion or external transmission | Policy approval alone grants no access | Synthetic classification and release-gate test |

### Additional boundaries

- Simulate immediate discard, finite pending-review expiry and failure. Check original deletion within 24 hours of each applicable event. Verify seven-day terminal checkpoint expiry, 30-day sanitized log expiry and 12-month minimal usage retention subject to obligations.
- Test mixed scans, multi-column ordering, duplicates, misleading types, corrupted files, decompression bounds, unexpected embedded content, missing text and link conflicts. Test 10 pages, 50,000 extracted characters, 20,000 JD characters, 10 uploads per account per hour and 10 seconds parsing at and beyond limits.
- Vary identity, purpose and data scope during retries. Inspect every operation's reviewed payload. Exercise expired sessions, private artifact status, revision mismatch, storage denial and revocation fallback. Confirm deletion of individual JDs, workspaces, reports and exports leaves no accessible derivative in scope.
- Check zero scored terms and Partial versus Missing alternatives. Confirm one shared automatic retry only with all five guards. Test the ₹100 authorized synthetic evaluation ceiling, ₹1 interview, ₹0.50 rewrite, ₹1 extraction and fresh ₹3 full regeneration limits. Confirm the 30-second call timeout and 30-second queue expiry shorten to remaining active time. Measure p95 separately.
- Review [deployment prerequisites](TECH_STACK.md) against dated evidence for every processing and backup location, transfers, costs, worker runtime and compiler isolation. Require explicit authorization for any external experiment.

## Release checklist

- [ ] Run all five [failure scenarios](../DESIGN.md), including duplicate requests during processing. Confirm one job and one budget reservation.
- [ ] Test consent, redaction, account boundaries, file validation and deletion using [privacy checks](SECURITY.md).
- [ ] Run a second application without re-uploading the profile. Confirm the first export is unchanged.
- [ ] Measure p95 latency under the stated pilot load, including queue time. Record sample size, failures, model usage and cost. Test budget exhaustion and access to earlier exports.
- [ ] Record actual commands and results. List untested paths separately.
