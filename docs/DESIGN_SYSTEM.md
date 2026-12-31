# Interface guidelines

Profile → Job analysis → Draft review → Export is the primary path. The library reopens a specific revision. These interactions reflect the [accepted product rules](PRD.md). Screen layout and implementation remain subject to usability testing.

| Screen | User action | Required feedback |
| --- | --- | --- |
| Profile · BR01, BR03, BR04 | Review, correct and approve a reusable revision | Pair each uncertain value with its source. Show competing values and full link destinations. Mark unsaved edits. Explain that approving changes preserves earlier resumes. |
| Clarifications · BR02 | Answer, confirm a fact or Skip | Show the requirement and existing evidence. Distinguish the saved answer from approval for profile reuse. Reopen with prior answers visible. Mark Skip unresolved without adding a fact. |
| Analysis · BR05–BR06 | Inspect evidence and gaps | Show job quotes, Strong, Partial, Missing or Unknown, credit and both coverage labels. Separate eligibility conditions and conflicts from percentages. Show “Insufficient information” when appropriate. |
| Projects · BR07 | Review recommendations | Explain the six [ranking factors](SCORING_ENGINE.md) using contributions and job requirements. Indicate omissions. Keep project rank separate from coverage. |
| Studio · BR01, BR08 | Compare, edit and approve | Show original and revised wording, evidence, page count and changed verification state. Identify the exact unsupported assertion and offer correction, removal or factual confirmation before rechecking. |
| Layout · BR09 | Review proposed cuts | Show overflow, affected content and expected changes. Let the user decline and continue editing. Keep export blocked until checks pass. |
| Library · BR10 | Reopen, compare and restore | Show role, save time, selected revision and latest valid export with its originating version. Preserve intervening history and distinguish restored content from newer profile data. |
| Export · BR11 | Download checked PDF or editable source | Distinguish preview from final output. Identify failed fields, text differences or broken destinations. Keep previous valid downloads identifiable. |
| Preparation · BR12 | Review questions and learning actions | Name the selected version and show supporting claims. Keep learning suggestions outside the resume preview and downloads. |

Use visible labels, keyboard-accessible controls and text alongside status colors. Stack panels on narrow screens. Preserve entered values after errors. Never silently remove meaningful content or change personal links.

## Generation and spending feedback

Use [generation states](ARCHITECTURE.md) for progress. Retry is an activity within an active state. Refusals and spending restrictions are messages, not additional job states. Keep draft and previous-download links visible when authorized. Use plain language and accessible status updates. Never expose provider errors, internal IDs, billing records, prompts or sensitive details.

| Condition | Suggested message | Actions and preserved work |
| --- | --- | --- |
| QUEUED | Waiting for a processing slot. | View status, cancel or reopen later. Keep saved inputs. |
| RUNNING or VERIFYING | Preparing your draft or checking its claims. | Show the current stage. Cancel or leave the page and return to the same job. |
| WAITING_FOR_USER | Your answer could change this match. | Show the expiry time, answer, Skip or cancel. Preserve prior progress. If resumption is blocked, retain the answer. |
| Safe retry in progress | An attempt failed. Retrying once. | Wait or cancel. Keep earlier validated stages. |
| FAILED_RETRYABLE | Processing stopped. Your saved progress is available. | Explain the reason, including queue timeout. Resume when eligible or cancel. |
| FAILED_FINAL | This request cannot continue. | Show safe correction guidance. Retain earlier versions. Starting again requires a new authorized request. |
| RECONCILIATION_REQUIRED | We are checking whether the last request completed. | Check status later or cancel further work. Avoid duplicate submission. Keep checkpoints. |
| Queue full or account busy | No new job started. | Retain the form. Retry later or open the existing generation. |
| CANCELLED | Processing stopped or the unanswered question expired. | Reopen saved work or explicitly start again. Prior charges may still be pending. |
| PREVIEW_READY | Your draft is ready to review. | Compare, edit and verify before approval. Preserve the last checked export. |
| Monthly limit reached | Additional AI work is paused for this period. | Edit manually, view reports or download earlier approved files. |
| Insufficient generation allowance | This operation cannot fit the remaining allowance. | Review the draft and use local checks. A retry cannot reset the cap. |
| Pending financial reconciliation | Some allowance is reserved until prior usage is confirmed. | Check again later. Keep working manually. |
| Temporary processing restriction | AI processing is temporarily unavailable. | Keep edits, use local extraction and scoring, or return later. |
| Verification unavailable | This change still needs verification. | Review evidence or revise the claim. Block a new export until all [checks](PRD.md) pass. |

## Privacy and recovery interactions

Use [PR01–PR16](SECURITY.md) for scope and timing. Do not put sensitive payloads in error messages or analytics.

| Interaction | Display and action |
| --- | --- |
| Consent and transmission review | Name the provider and purpose. Show the actual minimized fields and excluded categories. Offer correction, explicit opt-in or manual use. Require a fresh choice when scope changes. |
| Uncertain redaction | Pause sending. Highlight the local field and allow removal or correction, then repeat checks. No “send anyway” shortcut. |
| Withdrawal | Explain that future calls stop, already sent information may not be recallable and saved work remains. Keep account deletion separate. |
| Expired private access | Offer a newly authorized download. Never reuse an expired grant or expose another owner's file details. |
| Upload rejected | Explain the field, applicable limit or supported replacement. Keep other valid inputs. Show pending review expiry and flag incomplete text and competing link targets. |
| Session expired | Hide private content, request sign-in and recover unsaved work where feasible only for the same owner. Never display another account's draft. |
| Concurrent edit | Mark the local form unsaved. Show the latest saved revision and local differences. Offer reload, compare or intentionally save a new revision after review. Warn before discarding edits. |
| Remove versus erase | Show exact dependencies. Explain whether historical revisions retain the information. Offer explicit confirmation for permanent erasure. |
| Account closure | Reauthenticate before displaying impact. Show stopped access, affected records, local-copy limits and separate active and backup deadlines. Provide cancel and explicit confirmation actions. |
| Cleanup progress and failure | Distinguish requested, access blocked, active removal, backup expiry pending and completion. Provide privacy-safe status or recovery guidance without restoring a revoked session. Keep failed steps pending for retry and escalation. |
