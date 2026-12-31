# AI workflow and product checks

The [accepted business rules](PRD.md) constrain every draft, including deterministic fixtures. [Operational policies](DECISIONS.md) are accepted. Worker implementation, schemas and provider integrations remain design work. Use synthetic responses under D3. No permission for external processing follows from these rules.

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

## External request boundary · PR01–PR05, PR15

Start from locally extracted text. Never send an original file or full profile. The following are maximum categories to consider for the named operation. Send only necessary reviewed fields, using opaque references.

| Operation | Minimum candidate content where required |
| --- | --- |
| Assisted resume extraction | Only ambiguous redacted professional fragments, generalized education or experience and requested field types |
| JD analysis | Reviewed job requirement text only. No candidate fields |
| Semantic matching | One relevant requirement and related skills, contributions or generalized experience |
| Resume generation or independent rewrite | Selected requirements and relevant generalized projects, confirmed contributions and supported achievements. For rewriting include only the selected passage and supporting facts |
| Claim verification | Redacted assertion and minimal attributable evidence excerpts |
| Interview preparation | Selected approved revision's relevant claims, professional context and reviewed gaps |

Separate identity locally. Block names, contact details, personal and social URLs, photos, addresses, government and student identifiers, secrets, confidential information and unnecessary metadata under [PR02](SECURITY.md). Review free text including JDs and answers. Use stable application-scoped placeholders where appropriate, never as proof of anonymity. Pause on uncertainty. Validate structured responses, attribution, factual support and ownership before local restoration of approved values. Document instructions and AI output cannot change policy, authorize spending, access files, execute commands, approve claims or expand transmission scope.

Development uses synthetic data with live access disabled. Unpaid Gemini evaluation accepts authorized synthetic non-sensitive inputs only. Apply the ₹100 synthetic evaluation ceiling with separate spending authorization. Real processing, paid or otherwise, remains blocked until all [PR04 gates](SECURITY.md) pass.

## Logical operations · OR01–OR03

One generation produces one tailored draft from frozen inputs. Count JD extraction, AI matching, drafting, AI verification, automated corrections and permitted retries together. A user-requested regeneration is a new authorized operation with its own generation cap. Interview preparation, AI profile extraction and independent AI rewriting are separate operations. Each paid operation counts toward monthly spend and needs a bounded reservation. Pilot ceilings are ₹1 per interview preparation request, ₹1 per AI profile extraction and ₹0.50 per independent rewrite. Full regeneration requires separate authorization and its own ₹3 generation ceiling. Do not dispatch without an approved bound.

Manual editing, viewing prior resumes, downloading files, PDF compilation, deterministic scoring, local extraction and deterministic verification use no external AI budget. Track infrastructure, storage and compilation costs separately.

| Required result | Provider use in a possible live workflow |
| --- | --- |
| Validated job requirements | First candidate call if no compatible analysis exists. Reuse an authorized validated result for the same frozen job and extraction dependencies including prompt and model versions. Reference its original attempt. Never rebill or re-settle that call. Recheck any profile-dependent matches separately. |
| Matching, clarification and selection | Prefer deterministic comparison and [ranking](SCORING_ENGINE.md). Optional AI assistance for ambiguity counts toward the same generation. |
| Tailored draft | Second candidate call for AI drafting. Send only permitted evidence and opaque IDs. |
| Verified claims | Deterministic checks are required. Third candidate call for semantic assistance if needed. Block unsupported or unverifiable claims even if model structure is valid. |
| Correction and preview | Prefer evidence-backed local correction. Any additional AI correction needs a distinct bounded purpose and fresh checks. Re-verify before preview. |

Aim for approximately three normal calls where quality allows. Reuse may reduce calls. Never skip necessary verification to meet a call count. In development, simulate every provider step with deterministic fixtures, including malformed output and interrupted attempts. No external spend or fallback. Follow [mode gates](DECISIONS.md) for evaluation and production.

## Before each provider attempt

1. Verify owner, authorization, consent, mode, execution ownership and remaining deadline. Minimize data, remove contact details even in free text and pause on uncertain redaction. Immediately before each external transmission, including resumed work, recheck the live account, provider configuration, purpose, permitted data, consent version, withdrawal and deletion status. Stop queued work on withdrawal. Never assume prior dispatch can be recalled.
2. Count all input tokens including instructions, context and structured output definitions. Bound maximum output tokens and every other model-specific billable category. Include any fixed charges. Use the selected model's versioned price schedule and versioned currency conversion. Unknown, stale or unbounded rates or usage must stop dispatch.
3. Calculate the worst case using exact arithmetic. Sum each maximum quantity times its applicable rate including pricing tiers, convert conservatively into INR and round the reservation upward. Include permitted future attempts and corrections once in the operation plan. Recalculate on any model, price, input or output limit change.
4. Compare settled usage plus unresolved exposure plus the remaining worst case with the stage plan, operation ceiling and [monthly allowance](DECISIONS.md). Cover the remaining plan with uncommitted held funds or an atomic top-up within all limits. Retain the maximum applicable reservation for unresolved charges in the original Asia/Kolkata accounting period until reconciliation. Reject if bounds cannot fit. Check again on resumption, including a period change.
5. Persist the attempt and dispatch intent. Validate structured output before checkpointing. Record usage independently of response quality and apply [settlement and recovery](ARCHITECTURE.md). No provider price or token rate is assumed.

## Automatic retries and corrections · OR09–OR11

The [baseline timeout retry](../DESIGN.md) is conditional. Allow **one automatic provider retry total per logical generation**, across stages and restarts. Persist consumption of the shared allowance before retrying. Recheck safe repetition, remaining spend, retry count, current authorization and operation deadline. Use bounded delay with jitter for transient failures. Honor provider retry instructions only if compatible with those bounds. If the instructed wait cannot fit, stop automatic retries.

| Observation | Action |
| --- | --- |
| Connection failure proven before submission or confirmed unprocessed request | Eligible for the shared retry after checks. A worker restart before any dispatch is checkpoint recovery. |
| Rate limit or provider server failure | Retry only with evidence of safe repetition and bounded liability. An error code alone cannot prove non-processing. |
| Authentication failure or invalid input | No automatic retry. Stop and request correction or reauthorization. Changed inputs require a new request. |
| Malformed response | Reject before saving, account for any charge and preserve valid checkpoints. A safe repetition for the same output consumes the retry. |
| Unsupported generated claims | Block affected wording. Request evidence, remove or correct with review. A planned correction addresses a specific identified defect with changed instructions. Repeating the same task is a retry. |
| Insufficient budget or exhausted retry allowance | No automatic dispatch. Preserve checkpoints and distinguish recoverable restrictions from a final failure. Manual resumption never resets the allowance. |
| Timeout or uncertain provider outcome | Stop automatic repetition unless confirmed safe. Retain exposure and reconcile if uncertain. After a second confirmed-safe timeout fail to a recoverable checkpoint without another automatic retry. |
| Response arrives after timeout | Match original attempt, reconcile usage once and reject stale writes. Never let late success silently replace newer work. |

Corrections and retries share the ₹0.70 reserve and the ₹3 total. Every correction needs a bounded plan and deadline. No recursive correction loop or relabeling retries to bypass limits. Independent operations cannot borrow a generation's retry allowance.

## Timing and monitoring · OR10, G12

| Stage | Initial planning time |
| --- | ---: |
| Queue waiting | 10 s |
| JD analysis | 15 s |
| Matching and selection | 5 s |
| Resume generation | 25 s |
| Verification | 15 s |
| Preview preparation | 10 s |
| Contingency | 10 s |
| **Envelope** | **90 s** |

These are unverified allocations. A provider request times out at the earlier of 30 seconds or its remaining processing deadline. Queue expiry is 30 seconds per admission from enqueue to claim. The 10-second queue allocation is a planning target. Measure each stage from start to validated checkpoint, including delays and retries. Enforce a 120-second overall active processing deadline from submission across queue waits, attempts and recovery, pausing for user-controlled clarification only. On expiry stop dispatch, preserve checkpoints and account for any outstanding attempt. No queue episode, individual call or retry may exceed the remaining active time. Restart never resets the clock. The 120-second hard limit is distinct from the performance objective.

Measure submission through available PREVIEW_READY including acknowledgment, every queue interval, restart delays and retries. Subtract only user-controlled clarification time from question display until answer, Skip or expiry. Report it separately alongside wall time. Target active p95 **under 90 seconds**. Report queue, acknowledgment and stage distributions separately. Test at [pilot load](../DESIGN.md) and report bursts separately. Include sample size, arrival pattern, input sizes and provider mode. For all unique submissions show admitted, rejected, completed, cancelled, pending and failed counts, including queue and provider timeouts. Report rejection rate per submission, failure and timeout rates per admitted job, and identify the successful preview population used for latency percentiles. Report duplicate requests separately.

Record opaque generation and operation IDs, attempt, processing stage, provider, model identifier, prompt version, input and output token counts, other billable units, pricing and currency conversion versions, reserved amount, estimated and actual expenditure, processing duration, retry count, settlement status and timestamp. Unknown actual cost stays unknown. Keep resumes, personal details, secrets and candidate-containing prompts out of telemetry. Restrict provider references to reconciliation needs.

Notify on monthly committed exposure (settled plus outstanding) at **70%** informational, **85%** review expenditure, **95%** critical warning and **100%** block additional expenditure. A smaller remaining amount may already fail an individual preflight. See [manual alternatives](DESIGN_SYSTEM.md).
