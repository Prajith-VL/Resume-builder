# Proposed V1 architecture

Use one web client and one backend with small modules. Run document compilation in isolation. Keep the first end-to-end demonstration independent of a live model.

~~~mermaid
flowchart TD
  UI[Web editor] --> API[Owner checked API]
  API --> P[Profile and evidence]
  P --> DB[(Private data)]
  API --> J[Generation job]
  J --> C[Compare requirements]
  C --> D[Draft and verify]
  D --> V[Saved revision]
  V --> R[Isolated renderer]
  R --> Q{Checks pass?}
  Q -->|No| UI
  Q -->|Yes| F[Private export]
~~~

| Boundary | Input → output | Responsibility |
| --- | --- | --- |
| Profile | Imports or manual facts → approved revision | Store original evidence and link targets. Identify conflicting values for review. |
| Analysis | Job text and approved facts → requirements and matches | Preserve source spans. Separate eligibility from coverage. |
| Generation | Selected facts and matches → draft claims | Apply consent, redaction and budget controls before calling a provider. Verify claim support before approval. |
| Editor | Draft and user changes → saved revision | Preserve prior revisions. Invalidate checks on edits. |
| Export | Approved revision → checked PDF and source | Merge contact details locally, escape text, compile controlled templates and compare extracted text and links. |

## Recovery

Persist the job before acknowledging it. Bind each job to the owner, request ID and exact input revisions. Reuse the job for identical retries. Checkpoint validated stages. Never replace the last valid export with a failed attempt. See [API](API_SPECIFICATION.md) for responses.

## First demonstration

A signed-in user saves one synthetic project, reloads it and exports a controlled one-page sample. A second account cannot read the project. This exercises storage and rendering early. Import, ranking and AI come later.
