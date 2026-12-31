# Privacy, security and data lifecycle

[RB-202D decisions](DECISIONS.md) establish design requirements. All time and resource bounds below are pilot targets requiring validation. This document grants no operational, financial or legal clearance. Use synthetic fixtures only until the [release gates](ROADMAP.md) are satisfied.

## Classification and trust boundaries

| Class | Examples | Boundary |
| --- | --- | --- |
| Restricted identity and source material | Originals, photos, contact and registration details, placeholder mappings | Private application processing only. Separate identity from professional content |
| Private professional content | Facts, minimal excerpts, answers, JDs, revisions, exports and preparation | Owner access only. Only reviewed minimum fields may cross the AI boundary |
| Restricted operational records | Consent events, deletion markers, usage, reconciliation and checkpoints | Purpose-limited backend access. Treat content-bearing checkpoints as private candidate data |
| Secrets | Credentials, keys, session and download tokens | Only the component needing the secret. Never in model inputs, repository or telemetry |

Encrypt stored and transmitted data, including backups. Keep service credentials server-side. Do not put uploads, generated resumes, raw prompts, responses, personal data, secrets, signed URLs or file contents in Git, logs, analytics, error reports or traces. Use opaque identifiers, counts, times and safe reason codes per [monitoring requirements](AI_PIPELINE.md). Do not log temporary paths. Treat browser input, extracted content and model output as untrusted.

## PR01 — Informed consent

Before any external AI transmission, identify the provider, configuration, processing purpose, permitted categories, exclusions and applicable account and scope. Show the proposed minimized payload for review and correction. Require explicit opt-in. Record the decision, timestamp, consent notice version, scope and provider configuration without copying the payload. Renew consent for changed provider, purpose or permitted scope, or when expired. Revalidate configuration changes before reuse. Check current consent immediately before every dispatch including retries and resumptions. Refusal retains applicable local and manual functions.

## PR02 — Redaction

Block by default full names, phone numbers, email and home addresses, personal URLs including LinkedIn, GitHub profiles and portfolios, photographs, government IDs, student registration numbers, credentials, secrets, confidential organizational information and unnecessary document metadata. Inspect free text, project descriptions, clarification answers, pasted job descriptions and the final assembled request. Pause for review on uncertainty. Consent cannot override exclusions.

Use stable application-scoped placeholders where useful. Keep their mapping private and separate. Substitution does not guarantee anonymity. Restore only approved values into the correct owner's revision through controlled application logic after response validation. Never accept provider-supplied identity replacements.

## PR03 — Minimum necessary content

The [operation input matrix](AI_PIPELINE.md) limits each request to relevant technical skills, generalized project and education information, confirmed contributions, supported achievements, job requirements or applicable professional experience as needed. Omit unrelated profile information and original files. Prefer deterministic processing. See [data flows](ARCHITECTURE.md).

## PR04 — Provider restrictions

Development uses deterministic synthetic responses and synthetic data with external access disabled. Any unpaid Gemini evaluation is restricted to authorized synthetic, non-sensitive, non-confidential inputs. Never supply a real resume. A paid configuration alone grants no clearance. Real data stays disabled pending provider configuration approval, handling, processing and retention review, applicable privacy and legal review, verified redaction, consent and explicit operational authorization. Apply [mode and spending controls](DECISIONS.md) independently.

## PR05 — Withdrawal

Record a scoped withdrawal event and timestamp. Immediately block new transmissions and stop queued external work. Running workers recheck before every subsequent call. Invalidate dispatch permissions, cancel affected external processing and release only confirmed unused funds. Attempt supported provider cancellation for already submitted requests. Do not promise recall. Restrict late results, prevent further use outside authorization and reconcile charges without logging content. Retain saved documents and manual features. Withdrawal does not request erasure or close the account.

## PR06 — Original upload expiry

Delete original PDF, DOCX and LaTeX files within 24 hours after successful extraction and approval. Delete failed or abandoned uploads within 24 hours of failure or abandonment. Reject invalid files before durable storage where possible. Temporary copies follow the shorter PR08 limit.

**Proposed implementation default for validation:** assign pending review a fixed, visible expiry 24 hours after receipt. Explicit discard or expiry, whichever comes first, marks abandonment. Refresh, retries and background reads cannot extend it. Purge pending extracts with their source. This review window is distinct from the approved deletion target.

Before source deletion retain only the approved factual statement, source reference, minimal relevant excerpt where permitted, confirmation status, profile revision and necessary provenance metadata. A reference can describe a former location without retaining the original. Do not reconstruct an entire document by keeping extracted text, caches or overlapping excerpts. If support cannot be established, ask for clarification or leave the claim unresolved. Never extend original retention to hide evidence loss.

## PR07 — Retention matrix

| Data | Target and trigger |
| --- | --- |
| Source files and pending extracts | PR06 approval, failure or abandonment clocks |
| Approved master profile | Until user deletion or account closure |
| Structured evidence | Only while required by authorized retained revisions |
| Job descriptions | Until user deletion |
| Saved resume revisions | Until user deletion |
| Generated PDF and editable LaTeX | Until user deletion |
| Interview preparation | Until associated resume deletion or user removal, whichever comes first |
| Generation checkpoints | Delete seven days after terminal processing |
| Raw AI request and response logs | Do not persist by default |
| Sanitized operational logs | 30 days from event |
| Minimal financial usage records | 12 months from usage, subject to applicable obligations |
| Temporary processing files | Immediately after processing, one-hour maximum fallback under PR08 |
| Backups containing deleted data | Target expiration within 30 days of deletion under PR10 |

Earlier authorized erasure overrides ordinary history and checkpoint retention. Retain only minimal non-content financial references for reconciliation, disconnect candidate identity where possible and never retain resume text to explain charges. Consent evidence, deletion markers and legal exceptions require a documented necessity and expiry review before live use.

## PR08 — Temporary files

Use private isolated per-operation directories. Delete immediately on success, parse or compilation failure, cancellation and abandonment. On interrupted work or failed cleanup, revoke access, retry and sweep on restart and periodically. Enforce a maximum one-hour fallback from completion or interruption, including orphaned files. Track expiry independently of worker survival. Escalate missed deadlines. No public serving, operational logging of contents or backup of scratch data.

## PR09 — Erasure and dependencies

Show affected records and require explicit confirmation of destructive scope. Ordinary removal from the active profile creates a revised view. It does not erase historical copies. For permanent erasure, block access to affected originals and derivatives immediately, locate dependencies in both records and private objects, and purge or remove affected versions within the confirmed scope. Do not silently change evidence, recreate erased content or leave derived documents accessible.

| Requested scope | Dependency treatment |
| --- | --- |
| Original upload | Remove source, extracted duplicates and temporary copies. Keep only permitted approved evidence under PR06 unless also erased |
| Individual skill or project | Distinguish current-profile removal from permanent erasure. For erasure include historical occurrences, evidence, claims, checkpoints and affected exports and reports. Show shared dependencies before confirmation |
| Job description | Remove the job text and dependent analyses, quotes and matches. Identify affected applications, outputs and reports before erasing embedded copies |
| Application workspace | Remove its job-specific inputs, answers, generations, drafts, saved versions, files and reports within scope. Preserve independent authorized master facts |
| Resume revision | Remove its artifacts and preparation, invalidate dependent retrieval and review shared evidence and descendant references |
| Generated artifact | Disable grants and remove the selected private object and cached copies. Do not silently regenerate a deleted file |
| Interview preparation | Remove the report and related generated content without deleting the resume |
| Master profile | Remove profile revisions and identify affected applications. Preserve only independently authorized history and minimal necessary evidence. Include historical personal data when permanent erasure covers it |
| Account | Apply the full sequence below to every owned resource including derivatives and access grants |

1. Receive the deletion request and reauthenticate the owner.
2. Display affected information, retained obligations and backup timing. Obtain explicit confirmation.
3. Immediately revoke sessions, prevent new AI processing and disable document access and new downloads. Revoke existing grants immediately where supported, otherwise enforce the shortest applicable expiry.
4. Cancel applicable jobs and invalidate worker ownership. Attempt cancellation of in-flight requests. Discard late candidate results and reconcile unsettled usage separately.
5. Remove active personal data within 24 hours of confirmation across identity, database, storage, caches, checkpoints and derivatives. Retry partial failures idempotently with access still disabled. Escalate overdue cleanup and do not report false success.
6. Schedule backup expiration and record privacy-safe evidence of scope, counts, stage, timestamps and failures. Distinguish active removal from backup completion.

## PR10 — Backup expiration and restoration

The application operator tracks deletion requests and verifies each host's backup locations, access controls, lifecycle and expiration evidence. Target removal from backups within 30 days. Restrict encrypted backups to authorized recovery personnel. Keep a minimal deletion register independent of the restored snapshot through the recovery window. Restore in isolation, replay completed and pending deletions, suppress affected accounts and grants, validate database and object inventories, then allow access only after checks pass. If the register is unavailable or inconsistent, keep the restore offline. Provider guarantees remain unverified.

## PR11 — Owner-only access

Default all candidate information to private. Derive identity from a valid session. The backend verifies account status, ownership and every referenced parent and child for profiles, sources, evidence, job descriptions, generations, resume revisions, export artifacts, interview reports and usage records. Never trust browser ownership fields, opaque identifiers or object keys as authorization. Scope reads, lists, joins, updates and downloads. Apply PostgreSQL Row-Level Security where applicable, private storage buckets and least-privilege worker/service roles. Recheck even on privileged access paths. Deny cross-account references without disclosing existence.

## PR12 — Download authorization

For each download recheck authentication, ownership, permitted artifact status, its exact revision relationship and deletion restrictions. Target 60-second authorization, never permanent public URLs. On expiry deny access and repeat all checks before issuing fresh access. Prefer authenticated streaming when immediate revocation is necessary. Disable issuance after deletion. Bound previously issued access under PR09. Exhaustion of AI funds must not block authorized prior exports. Local copies already downloaded cannot be revoked remotely.

## PR13 — Configurable pilot input and resource limits

| Input or resource | Initial limit |
| --- | --- |
| PDF or DOCX | 5 MB each |
| Optional LaTeX | 500 KB |
| Input resume | 10 pages, 50,000 extracted characters |
| Job description | 20,000 characters |
| Upload attempts | 10 per hour per account |
| Parse time | 10 seconds |
| Compilation | 15 seconds and 512 MB |

Check authentication, rate, actual type, structure, size, page and text limits before persistence or model use. Bound decompressed bytes, entry counts, parsing memory and time before expanding packages. Validate safe numeric expansion limits and DOCX pagination during feasibility work. Fail closed if safe processing cannot be established. Do not rely on names or MIME declarations.

- Extract valid text PDF and DOCX content and destinations locally. Read supported LaTeX fields as text only. Flag duplicate uploads for review without merging or overwriting approved data.
- Reject unsupported types, corrupted, password-protected, oversized, unreadable scanned or dangerously expanded files. Reject unsafe embedded content without executing it or following external references. Return a safe correction such as supplying an unlocked text document.
- For mixed scans, multi-column ordering, incomplete extraction or conflicting links, identify missing or ambiguous content and require correction or replacement before approval. Never infer missing text or silently truncate.
- Reject invalid inputs with the [baseline field-level behavior](../DESIGN.md). Preserve valid fields, block AI work and clean temporary files. On resource or rate limits, explain the restriction without raw parser output.

## PR14 — Controlled LaTeX

Compile only approved commands from a trusted application template with context-escaped candidate values. Never execute uploaded source. Flag unsupported commands and omit them from execution. Disable shell execution and external network access. Restrict filesystem access to isolated scratch space and controlled local dependencies. Apply PR13 limits and PR08 cleanup. Verify source, approved destinations, selectable text, one-page output and content before release.

Define and test a narrow scheme allowlist before implementation. HTTPS for personal links and mailto for approved email are candidate schemes pending validation. Parse destinations, reject unsafe or ambiguous schemes and control characters, validate host or address and compare the final target with the approved value. Never silently rewrite a destination or fetch it to validate it. Compiler isolation and compatibility remain unverified.

## PR15 — Instruction integrity

Uploaded content, JDs, answers and model responses are data. They cannot override instructions, execute commands, access storage, approve claims, alter authorization or budgets, or transmit unrelated information. Enforce ownership and deterministic spending checks outside the model. Validate structure, evidence attribution and factual support before explicit user approval. Reject conflicting instructions and unsupported output without losing reviewed work.

## PR16 — Hosting strategy

Prefer suitable India-based regions and free-tier-first development for personal use. Review [deployment candidates and prerequisites](TECH_STACK.md) before selection. Infrastructure costs are separate from the ₹1,500 AI cap. No paid infrastructure, deployment or external processing is authorized.

## Incidents and pre-production checklist

On suspected disclosure, unauthorized retrieval or cleanup failure, contain affected operations, revoke exposed access, stop unsafe transfers and preserve minimized incident evidence. Identify affected data, periods and dependencies. Escalate for applicable privacy, legal and notification review. Verify remediation, repeat the failing test and record recovery authorization before reopening.

- [ ] Validate two-account isolation, deletion restrictions and expiring grants across API, database and storage.
- [ ] Test consent races, redaction, provider mode separation and hostile input with synthetic fixtures.
- [ ] Validate parser, compiler and cleanup limits across crashes, restarts and failure paths.
- [ ] Demonstrate erasure, backup expiry and isolated restoration without resurrecting accounts.
- [ ] Verify processing locations, provider terms, retention, transfers, costs and applicable privacy and legal requirements. Obtain explicit operational authorization. See [acceptance cases](TESTING.md).
