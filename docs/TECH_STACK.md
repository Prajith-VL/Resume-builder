# V1 technology stack

The [owner decisions](DECISIONS.md) select the tools below. Stages refer to the [roadmap](ROADMAP.md) and indicate earliest intended use. Dependencies are functional prerequisites, not a package manifest. Introduce each tool only when its feature needs it. Pin versions during setup and document tested commands in [README](../README.md). No installation or feasibility result is implied.

## Accepted choices

| Technology | Responsibility and rationale | Stage | Depends on | Limit or check |
| --- | --- | --- | --- | --- |
| Next.js | Deliver the editor and route between views in one frontend | 3 | Browser and API boundary | Check session transitions and unsaved edits |
| TypeScript | Type editor state and API-facing values to catch mismatches early | 3 | Frontend tooling | Runtime input still needs validation |
| Tailwind CSS | Keep responsive spacing and layout consistent | 3 | Frontend styles | Check narrow layouts and zoom |
| shadcn/ui | Reuse accessible interaction patterns for dialogs and forms | 3 | Next.js, Tailwind CSS | Verify keyboard focus after customization |
| Lucide React | Give recurring actions consistent icons | 3 | React UI in Next.js | Pair icons with accessible labels |
| React Hook Form | Track corrections and unsaved form state | 3 | React UI | Test failed saves and retry |
| Zod | Validate client inputs for immediate field feedback | 3 | Form field definitions | Check parity with server validation |
| TanStack Query | Coordinate server reads and refresh saved revisions | 3 | Authenticated API | Check account changes and stale revisions |
| Python | Share one language across processing and backend rules | 3 | Backend runtime | Measure resource use on large inputs |
| FastAPI | Expose one authenticated API for all modules | 3 | Python | Request lifetime cannot guarantee job recovery |
| Pydantic | Validate input and structured response shapes consistently | 3 | Python and agreed contracts | Valid structure cannot establish factual support |
| SQLAlchemy | Centralize PostgreSQL access and transaction boundaries | 3 | Python and database connection | Test rollback and owner context across requests |
| Alembic | Track database changes reproducibly | 3 | SQLAlchemy and reviewed schema | Test upgrades on synthetic data before rollout |
| Supabase PostgreSQL | Persist private records and durable job state transactionally | 3 | Database access configuration | Test concurrent saves, duplicate requests and recovery |
| Supabase Auth | Supply session identity through a managed service | 3 | Auth configuration and frontend | Verify server validation, expiration and sign-out |
| Supabase Storage | Keep imports and exports in private objects | 4 | Owner identity and access policies | Test denied downloads and orphan cleanup |
| PostgreSQL Row-Level Security (RLS) | Reinforce owner isolation where applicable | 3 | Verified database roles and owner context | Test actual access paths with two owners. Keep API checks |
| Deterministic synthetic provider | Replay success and failure cases without sending data externally | 3 | Small provider interface and fixtures | Cannot measure Gemini quality, latency or cost |
| Pytest | Exercise backend rules with repeatable fixtures | 3 | Python | Include failure cases and integration checks |
| Playwright | Verify signed-in journeys across browser screens | 3 | Running frontend and API | Browser checks alone cannot prove storage isolation |
| GitHub Actions | Repeat checks on reviewed changes | 3 | GitHub and test commands | Check runner limits and exclude private artifacts |
| Docker | Reproduce runtime and processing environments | 3–4 | Local runtime and build inputs | Validate isolation and host compatibility separately |
| GitHub | Track source and review history in one place | 2 | Git and repository access | Keep secrets, uploads and generated resumes out of Git |
| Codex | Assist with documentation and scoped engineering work | 2 | [Repository instructions](../AGENTS.md) | Review diffs and independently verify checks |

## Selected tools requiring feasibility validation

Selection authorizes planning. The [experiments](ROADMAP.md) must establish suitability before relying on the corresponding capability.

| Technology | Responsibility and rationale | Stage | Depends on | Limit or check |
| --- | --- | --- | --- | --- |
| PDF.js | Preview PDF pages in the browser for visual review | 4 | Authorized PDF bytes and frontend | Compare preview with actual selectable text and destinations |
| pypdf | Extract text and inspect PDF links within Python | 4 | Bounded processing of text PDFs | Compare reading order, annotations and empty scans against fixtures |
| python-docx | Read DOCX paragraphs and recover link information | 4 | Validated DOCX package and Python | Check split text runs and actual hyperlink targets |
| Jinja2 | Populate the fixed template from approved fields | 4 | Python, trusted template and context-specific escaping | Verify special characters and URLs cannot become template instructions |
| Controlled LaTeX template | Produce editable source and predictable one-page layout | 4 | Approved revision, links and Jinja2 | Check fonts, escaping, overflow and supported preferences |
| Tectonic | Intended compiler for isolated PDF generation | 4 | Trusted source, local assets and compatible host | Prove offline compilation, resource limits and deployment feasibility |
| Gemini API | First intended live writer through the same provider boundary | 5–7 evaluation, conditional | Owner authorization, privacy review, cost controls and structured validation | Check quality, pricing, redaction and operational fit before adoption. No live access approved here |

## Unresolved deployment choices

| Candidate | Intended role and reason to evaluate | Stage | Depends on | Check before selection |
| --- | --- | --- | --- | --- |
| Vercel | Frontend hosting candidate for Next.js | 3 assessment | Frontend build and API connectivity | Session flow, uploads, region and recurring cost |
| Railway | Backend hosting candidate for a single packaged runtime | 3–4 assessment | FastAPI, database, storage and compiler assets | Job interruption, runtime limits, isolation, region and cost |
| Render | Alternative backend candidate for the same runtime | 3–4 assessment | Same workload and dependencies as Railway | Compare restart behavior, offline rendering, region and cost on identical inputs |

### D10 deployment prerequisites

[PR16](SECURITY.md) accepts a personal-use-first, free-tier-first strategy. Prefer India-based regions where suitable. Vercel, Railway and Render remain candidates. The selected Supabase Auth, PostgreSQL and Storage stack still needs an approved deployment configuration. Assess a container-capable host for the lightweight worker and an isolated rendering environment within the modular architecture.

- Map actual processing and backup locations, region availability, cross-region transfers and subprocessors for each frontend, backend, identity, database, storage and conditional Gemini configuration. Validate privacy, retention and applicable legal requirements before real use.
- Compare worker duration and restart limits against the 120-second active deadline, database connection and storage limits, network restrictions, access controls, region and recurring cost. Test private delivery, revocation and applicable RLS under real deployment roles.
- Prove compiler availability, controlled offline dependencies, filesystem isolation, disabled network and shell access, 15-second and 512 MB bounds, scratch cleanup and output checks in the intended runtime.
- Verify encrypted backup access, expiration within the 30-day target, independent deletion tracking and isolated restoration. Do not infer capabilities from service tier or price.
- Keep development synthetic. Unpaid Gemini evaluation is restricted to non-sensitive synthetic data. Paid access still requires [PR04 review](SECURITY.md). No candidate transmission or live expenditure is authorized.

Infrastructure, storage and compilation expenditure remain separate from the ₹1,500 monthly AI limit. Minimize recurring cost. No paid infrastructure is authorized. Record evidence against the [release conditions](ROADMAP.md) before selecting hosts or deploying.

## Deferred until justified by measurements

- Microservices, Kubernetes, Redis, Celery, dedicated queue infrastructure and distributed caching. Preserve durable execution, recovery and budget enforcement in the modular backend. Redis in the [internship example](EXAMPLE.md) is a job skill only.
- Vector databases, LangChain, multiple AI providers and multi-agent AI workflows. Keep V1 to the simple interface and one intended external provider.
- Subscription management and multiple resume templates. Personal use and one controlled template come first.

Reconsider only with measured need and explicit scope review.
