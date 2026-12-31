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
