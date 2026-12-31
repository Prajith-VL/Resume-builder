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

## Release checklist

- [ ] Run all five [failure scenarios](../DESIGN.md), including duplicate requests during processing. Confirm one job and one budget reservation.
- [ ] Test consent, redaction, account boundaries, file validation and deletion using [privacy checks](SECURITY.md).
- [ ] Run a second application without re-uploading the profile. Confirm the first export is unchanged.
- [ ] Measure p95 latency under the stated pilot load, including queue time. Record sample size, failures, model usage and cost. Test budget exhaustion and access to earlier exports.
- [ ] Record actual commands and results. List untested paths separately.
