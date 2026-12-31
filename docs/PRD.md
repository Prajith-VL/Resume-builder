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

## Accepted V1 business rules

The [decision log](DECISIONS.md) records owner approval. These twelve rules define observable behavior for R1–R8. [Scoring and ranking](SCORING_ENGINE.md) owns the numerical rules. Technical contracts and runtime verification remain outstanding.

| Rule | Requirement | User-visible behavior |
| --- | --- | --- |
| BR01 · Evidence and factual confirmation (D5) | R2, R5–R7 | Every factual assertion, including contacts, dates, technologies, ownership and metrics, needs supporting source evidence or explicit user confirmation of that assertion. Reviewing a draft or linking an unrelated fact proves nothing. Distinguish planned work from completed work. |
| BR02 · Clarification persistence (D6) | R4 | Preserve the question, answer or Skip with the relevant application and requirement. Distinguish a confirmed fact from an unresolved answer. Show what will be reused in the master profile and require approval for profile changes. Skip stays unresolved, adds no fact and gives no credit. |
| BR03 · Master profile (D11) | R1–R2 | Reuse the approved master profile across applications without another upload. Let the owner correct and approve a new revision. Preserve earlier resumes, their profile references and their exports through ordinary edits. |
| BR04 · Import conflicts | R2 | Show competing values, source locations and complete link destinations. Let the user select or correct the value before accepting it. Never silently prefer a file, merge contradictory facts or overwrite an approved value. |
| BR05 · Requirement scoring (D4) | R3–R5 | Explain each match using Strong, Partial, Missing or Unknown. Report profile and visible resume coverage separately, with evidence, gaps and a common denominator. |
| BR06 · Independent eligibility | R3–R4 | Quote each eligibility condition and explain satisfaction, conflict or insufficient evidence separately. Changing a graduation-year result never changes coverage. |
| BR07 · Intelligent project selection (D12) | R5 | Rank relevant projects using the six accepted factors. Explain selection with actual contributions and job wording. Surface omissions for review and preserve the master profile. A high rank cannot support an extra claim. |
| BR08 · Editing and re-verification (D13) | R5–R6 | Show original and edited wording. Invalidate affected checks on change. Keep unsupported wording out of approved output until removed, corrected or explicitly confirmed and rechecked. Keep unresolved work editable. |
| BR09 · Single-page overflow (D14) | R7 | Identify overflow and show specific proposed changes. Require approval before cutting meaningful content. If the user declines, retain the draft and block the overflowing export. After changes, recheck the affected claims and layout. |
| BR10 · Revision restoration (D15) | R6 | Let the owner review and restore a selected saved version without destroying intervening history or substituting the newest profile. Preserve the source context and prior valid files. Recheck edits to restored content. |
| BR11 · Resume export | R7 | Export an approved revision as editable LaTeX and a one-page selectable PDF. Check claim support, compilation, intended text and actual hyperlink targets. On failure identify the issue, retain the draft and previous valid export, and withhold faulty output. |
| BR12 · Interview preparation (D18) | R8 | Generate questions from the selected saved resume and its evidence. Offer practical learning actions for gaps separately. Never turn a recommendation into a claim or alter the export. |

## Generation progress and recovery · R3–R8

These [operational rules](DECISIONS.md) supplement the existing journey. The [interface states](DESIGN_SYSTEM.md) distinguish processing from approval and download availability.

- **Submission and progress (OR04, OR06–OR07).** Acknowledge only saved work. Show queued, active and verification progress. A double-click, refresh or network retry returns the same job and result. Explain conflicting changes. Explicit regeneration starts a separate authorized operation.
- **Interruption (OR08–OR11).** Reopen the same job after browser closure. Explain safe retries, blocked reconciliation and when recovery from a validated checkpoint is available. Preserve authorized structured inputs, drafts and prior results subject to retention and erasure. A late response must not overwrite reviewed work.
- **Waiting and cancellation (OR12–OR13).** Show the question, answer and Skip options, 24-hour expiry and cancellation. Release processing capacity while waiting. Recheck capacity and budget on resumption. Explain queue refusal, expiry and per-account conflicts without losing valid input. Cancellation stops further work without promising a refund.
- **Exhaustion (OR14).** Preserve authentication, profile and resume viewing, manual profile and resume editing, previous interview reports, approved downloads, local document extraction, deterministic scoring and deterministic verification. Preserve drafts and prior approved exports. Block new paid generation, regeneration, AI rewriting, AI-assisted extraction, AI interview preparation and AI-dependent verification when unaffordable.
- **New exports under restriction (OR14).** Allow only if all approval, factual verification, layout, source, text and link checks can complete without unavailable AI. An edited claim needing AI remains unresolved. Show how to edit, remove or supply evidence without promising verification.

## Privacy and editing requirements

The [privacy specification](SECURITY.md) defines the applicable limits and dependencies. The following extend R1–R8 without changing their identifiers.

| Journey | Acceptance condition |
| --- | --- |
| R1–R2 · Identity and upload | Require sign-in and owner access. Show rejection reasons and corrections without exposing private details. Explain original expiry, evidence retained and how to resolve incomplete extraction. |
| R1–R8 · Session expiry | Stop private operations, require sign-in and recheck ownership. Preserve unsaved changes where feasible for the same user without exposing them to another account. |
| R2–R5, R8 · External AI | Explain provider, purpose, allowed and excluded data. Let the user inspect the exact minimized fields, correct uncertain redaction, opt in or decline. Require renewed consent on scope, purpose or provider changes. |
| R1–R8 · Withdrawal | Offer a separate withdrawal action. Stop further transmissions, explain limits on recalling sent information and preserve saved documents. Without consent retain sign-in, local extraction, manual editing, deterministic scoring and checks, existing reports and authorized downloads. Permit new exports only when all checks pass locally. |
| R1, R6 · Conflicting edits | Use optimistic concurrency. Compare the submitted base revision with the saved revision at write time. Reject a stale save. Preserve unsaved edits where feasible and offer reload, comparison or intentional creation of a new revision after review. Never silently overwrite or transfer claim verification. |
| R7 · Private files | Authorize the exact permitted revision and artifact on each download. Expiry requires fresh checks. Budget exhaustion alone cannot deny previous valid exports. Explain that local copies are outside remote revocation. |
| R1–R8 · Removal and erasure | Show which profiles, projects, applications, versions, evidence, reports and downloads will be affected. Distinguish active removal from permanent historical erasure. Confirm destructive scope. Ordinary history preservation yields to authorized deletion. |
| R1 · Close account | Reauthenticate, review dependencies and confirm. Revoke access immediately, stop processing, explain cleanup and backup timing and report progress or failures without reopening deleted access. |

## Example that drives development

A fictional student built a Python API. The job requires Python and prefers Redis. Their source contains no Redis work. Show the Python evidence, ask about Redis and allow Skip. The final bullet can mention Python. Redis stays in the gap report. Strong mandatory Python and Unknown preferred Redis give 67% coverage after Skip. Expected graduation in 2028 satisfies the separate 2028 condition. A later profile edit must leave the earlier PDF unchanged.

If the draft adds “serving 10,000 users”, the Python source does not support the number. Reject that addition. If a later edit adds “deployed”, recheck that claim independently. Restoring the earlier supported wording cannot transfer approval to an unsupported edit. See [RB-201](EXAMPLE.md) for the historical fixture.

See [scope and limits](../DESIGN.md) for exclusions and failure behavior. See [tests](TESTING.md) for release checks.
