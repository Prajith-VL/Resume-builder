# Resume Builder

Turn a student’s approved project history into a job-specific resume with traceable claims and working links.

**Status** — Planning kit for V1. There is no application, install command or runtime configuration yet. The pilot targets are unmeasured. No real candidate data is included.

## Start a fresh Codex session

1. Open the extracted resume-builder directory itself in VS Code. If you have an existing project, compare files before copying anything over.
2. Read [the scope](DESIGN.md) and [the current task](docs/TASKS.md). Review proposed choices in [the decision log](docs/DECISIONS.md).
3. For a new project, initialize Git and commit this baseline before changing it. Keep private files outside the repository.
4. Paste the following request into Codex.

> Read AGENTS.md, DESIGN.md and docs/TASKS.md. Work on RB-201 only. Trace the synthetic example through the proposed contracts. Update the planning documents where the example exposes a gap. Explain which choices still need my decision. Do not install dependencies or write application code. Report the checks you performed and the next task.

## Where to look

| Question | Authoritative document |
| --- | --- |
| Who is this for, and what are our limits? | [Design](DESIGN.md) |
| What must the user be able to do? | [Requirements](docs/PRD.md) |
| How does data move? | [Architecture](docs/ARCHITECTURE.md) |
| What should Codex do next? | [Instructions](AGENTS.md) · [Tasks](docs/TASKS.md) |
| What comes later? | [Roadmap](docs/ROADMAP.md) |
| What is proposed and why? | [Decisions](docs/DECISIONS.md) · [Stack](docs/TECH_STACK.md) |
| How do we implement each feature? | [Data](docs/DATABASE.md) · [API](docs/API_SPECIFICATION.md) · [AI](docs/AI_PIPELINE.md) · [Scoring](docs/SCORING_ENGINE.md) |
| How do we check it? | [Interface](docs/DESIGN_SYSTEM.md) · [Privacy](docs/SECURITY.md) · [Tests](docs/TESTING.md) |

Only DESIGN.md is the existing baseline. Other documents are working drafts. Add actual setup and test commands here when the first runnable feature lands.
