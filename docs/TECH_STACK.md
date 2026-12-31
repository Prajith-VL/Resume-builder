# Candidate technology choices

These are proposals based on the developer’s existing experience. No dependencies are installed.

| Need | First choice | Check before adoption |
| --- | --- | --- |
| Web editor | Next.js with TypeScript | Test form recovery, keyboard use and preview layout |
| API and parsing | FastAPI with Pydantic | Validate malformed uploads and structured model output |
| Identity, database and private objects | Supabase Auth, PostgreSQL and Storage | Demonstrate owner isolation for rows and files |
| AI | Gemini behind a small provider interface | Check privacy terms, response quality and cost on synthetic inputs |
| PDF | Controlled LaTeX template and isolated compiler | Confirm supported fonts, URL preservation and offline compilation |
| Verification | Pytest and Playwright | Exercise both service rules and the signed-in journey |

Defer a dedicated queue service, vector database and multiple providers until measurements justify them. Pin actual versions during setup and record tested commands in README.
