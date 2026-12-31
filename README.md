# Resume Builder

Turn a student’s approved project history into a job-specific resume with traceable claims and working links.

**Status** — Planning kit for V1. There is no application, install command or runtime configuration yet. The pilot targets are unmeasured. No real candidate data is included.

## Current decisions

The owner accepted the modular architecture and [technology direction](docs/TECH_STACK.md) in RB-202A and the [twelve business rules](docs/PRD.md) in RB-202B. The [decision log](docs/DECISIONS.md) distinguishes accepted behavior from open policies and technical gaps.

Resolve import conflicts before approving reusable facts. Preserve clarification answers, prior revisions and personal links. Explain project selection, recheck edits, ask before cutting content and export only verified one-page output with editable source. Ground interview questions in the selected version and keep practice advice separate.

In the [synthetic walkthrough](docs/EXAMPLE.md), Python earns 2 of 3 points and skipped Redis stays unresolved. The [coverage estimate](docs/SCORING_ENGINE.md) is **67%**. Eligibility and project ranking are separate. The walkthrough records the earlier proposal state. Refer to the decision log for current approvals.

## Start a fresh Codex session

1. Open the repository root. Read [instructions](AGENTS.md), [scope](DESIGN.md) and the [current task](docs/TASKS.md).
2. Follow the requested task or the first Ready item. Check linked requirements, open decisions and [acceptance tests](docs/TESTING.md) before changes.
3. Use synthetic fixtures only. Keep private files outside the repository. No external processing or deployment is approved by these product rules.

## Where to look

| Question | Authoritative document |
| --- | --- |
| Who is this for, and what are our limits? | [Design](DESIGN.md) |
| What must the user be able to do? | [Requirements](docs/PRD.md) |
| How does data move? | [Architecture](docs/ARCHITECTURE.md) |
| What should Codex do next? | [Instructions](AGENTS.md) · [Tasks](docs/TASKS.md) |
| What comes later? | [Roadmap](docs/ROADMAP.md) |
| Which choices are accepted or open? | [Decisions](docs/DECISIONS.md) · [Stack](docs/TECH_STACK.md) |
| How do we implement each feature? | [Data](docs/DATABASE.md) · [API](docs/API_SPECIFICATION.md) · [AI](docs/AI_PIPELINE.md) · [Scoring](docs/SCORING_ENGINE.md) |
| How do we check it? | [Interface](docs/DESIGN_SYSTEM.md) · [Privacy](docs/SECURITY.md) · [Tests](docs/TESTING.md) |

DESIGN.md owns scope and pilot limits. The PRD owns product behavior. Data, API and processing contracts still require implementation review and feasibility checks. Add actual setup and test commands here when the first runnable feature lands.
