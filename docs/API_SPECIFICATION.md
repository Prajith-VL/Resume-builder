# Draft API contracts

All routes require authentication. Return 401 for a missing session and 404 for absent or inaccessible private objects. Enforce [input limits](../DESIGN.md) before processing.

| Route | Input | Success |
| --- | --- | --- |
| POST /profiles/revisions | Approved facts and contact fields | 201 with revision ID |
| POST /jobs | Pasted job text | 201 with job ID |
| POST /generations | Request ID, profile revision ID, job ID and AI consent | 202 with generation ID and status |
| GET /generations/{id} | Owner session | 200 with status, matches and available draft |
| POST /generations/{id}/answers | Requirement ID and answer or skip | 200 with updated status |
| POST /resumes/revisions | Generation ID, parent revision if any, content and approval | 201 with revision ID |
| POST /exports | Approved revision ID | 201 with export ID after checks |

Statuses progress from queued to running, optionally awaiting_answers, then ready or failed. A skipped answer leaves the match unresolved. Repeated identical generation requests return the same job. Reusing a request ID for different inputs returns 409.

Return 422 for invalid inputs or failed export checks, 503 for unavailable storage and 429 for exhausted AI budget. Errors include a stable code, affected field if applicable and recovery instruction. Never echo the resume in an error.
