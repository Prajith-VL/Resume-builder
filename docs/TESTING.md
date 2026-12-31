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

G01 and G02 require persistence, evidence integrity and verification tests once technical contracts exist. G03–G06 remain open. Continue [feasibility experiments](ROADMAP.md) separately.

## Release checklist

- [ ] Run all five [failure scenarios](../DESIGN.md), including duplicate requests during processing. Confirm one job and one budget reservation.
- [ ] Test consent, redaction, account boundaries, file validation and deletion using [privacy checks](SECURITY.md).
- [ ] Run a second application without re-uploading the profile. Confirm the first export is unchanged.
- [ ] Measure p95 latency under the stated pilot load, including queue time. Record sample size, failures, model usage and cost. Test budget exhaustion and access to earlier exports.
- [ ] Record actual commands and results. List untested paths separately.
