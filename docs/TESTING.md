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

G01 and G02 require persistence, evidence integrity and verification tests once technical contracts exist. G03–G06 remain open for implementation. G04 and G05 have accepted operational policies. Continue [feasibility experiments](ROADMAP.md) separately.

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

## Release checklist

- [ ] Run all five [failure scenarios](../DESIGN.md), including duplicate requests during processing. Confirm one job and one budget reservation.
- [ ] Test consent, redaction, account boundaries, file validation and deletion using [privacy checks](SECURITY.md).
- [ ] Run a second application without re-uploading the profile. Confirm the first export is unchanged.
- [ ] Measure p95 latency under the stated pilot load, including queue time. Record sample size, failures, model usage and cost. Test budget exhaustion and access to earlier exports.
- [ ] Record actual commands and results. List untested paths separately.
