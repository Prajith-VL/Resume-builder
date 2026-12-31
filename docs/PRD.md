# V1 product requirements

Students applying for software internships need to adapt an existing resume without losing links or claiming work they cannot explain. The main success test is a second application generated from an approved profile without another upload.

## User journey and acceptance criteria

| ID | User action | Observable result |
| --- | --- | --- |
| R1 | Sign in and save a profile | Only the owner can reopen or change it. A failed save leaves the form visibly unsaved. |
| R2 | Import a text PDF or DOCX and optionally a LaTeX source | Show extracted fields and link destinations for correction. Let the user approve a reusable revision. A scanned file with no text gets a clear recovery message. |
| R3 | Paste one job description | Separate mandatory, preferred and unclear requirements. Cite the relevant wording and flag eligibility conflicts independently. |
| R4 | Review the comparison | Show evidence for matches, ask focused questions about uncertain items and let the user skip. Skipped items remain unresolved. |
| R5 | Generate a draft | Rank relevant projects, explain the selection and trace every factual bullet to evidence. Show unsupported suggestions only as gaps. |
| R6 | Edit and compare | Show original and revised text. Recheck changed claims. Saving a new version preserves the previous one and its source profile. |
| R7 | Export | Deliver editable LaTeX and a selectable one-page PDF. Check the text and link targets. Offer specific cuts for approval if the page overflows. |
| R8 | Prepare for an interview | Show questions tied to the saved version and practical actions for missing skills. Keep recommendations out of the submitted resume. |

## Example that drives development

A fictional student built a Python API. The job requires Python and prefers Redis. Their source contains no Redis work. Show the Python evidence, ask about Redis and allow Skip. The final bullet can mention Python. Redis stays in the gap report. A later profile edit must leave the earlier PDF unchanged.

See [scope and limits](../DESIGN.md) for exclusions and failure behavior. See [tests](TESTING.md) for release checks.
