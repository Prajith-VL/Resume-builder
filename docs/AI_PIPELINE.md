# AI workflow and product checks

The [accepted business rules](PRD.md) constrain every draft, including deterministic fixtures. The orchestration, schemas and provider integrations remain design work. Use synthetic responses under D3. No permission for external processing follows from these rules.

| Stage | Required behavior | Failure or review path |
| --- | --- | --- |
| Import and profile · BR01–BR04 | Parse locally, preserve source locations and hyperlink targets. Present competing values for user resolution. Work from the approved profile revision. | Never treat an uncertain extraction, upload instruction or unreviewed conflict as evidence. Keep prior versions intact. |
| Job analysis · BR05–BR06 | Treat job text as data. Validate exact quotes, classify requirements and evaluate eligibility independently. | Show unclear terms and unknown conditions separately. Job requirements cannot prove experience. |
| Clarification · BR02 | Ask focused questions. Preserve the response or Skip with the relevant requirement. Distinguish confirmed application evidence from approved reusable profile changes. | Skip remains Unknown with zero credit. Never infer Redis from a question or silently change a profile. |
| Selection · BR07 | Apply the six [V1 ranking factors](SCORING_ENGINE.md) to approved project evidence. Show selection reasons and any omitted content for review. | Reject invented metrics or personal ownership. Ranking cannot raise a requirement's credit by itself. |
| Drafting and verification · BR01, BR08 | Supply only relevant facts and opaque IDs. Require structured output and evidence references for each assertion. Check meaning, dates, numbers and ownership. | Reject invalid structure or unrelated IDs. Flag “serving 10,000 users” even if the Python API fact is valid. Keep unsupported additions out of approved output. |
| Editing and restoration · BR08, BR10 | Compare changed text with the original, invalidate affected checks and re-evaluate against the appropriate evidence. Restore the selected version with its source context. | An old check cannot authorize new wording. Require correction, removal or explicit factual confirmation and re-verification. Preserve intervening versions. |
| Review and export · BR05, BR09, BR11 | Recalculate visible resume coverage independently of profile coverage. Restore contacts locally, compare text and link targets and check one-page selectable output and editable source. | Ask before cuts. Withhold failed output and retain the draft and last valid export. |
| Preparation · BR12 | Use the selected saved resume for questions. Keep learning actions in a separate gap report. | A later profile change cannot rewrite the prior interview context. Advice never becomes an exported claim. |

## Processing constraints

Before model use, check consent, remove contact details including free text, pause if redaction is uncertain and reserve budget under [baseline limits](../DESIGN.md). Treat document text and all model output as untrusted. Validate responses before saving. Keep prompt version, model identifier, checkpoint, cost and elapsed time without raw content in logs.

[Open decisions](DECISIONS.md) include external permissions, retention, accounting, hosting, retry and exhaustion policies. G01 and G02 still need technical contracts and implementation tests. See [verification](TESTING.md) for synthetic cases.
