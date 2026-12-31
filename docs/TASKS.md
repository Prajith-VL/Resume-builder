# Development queue

**Current stage 2 · Next task RB-201.** No application features are implemented. Ready means work may begin. Queued items depend on the preceding row unless specified.

| ID | State | Deliverable | Completion evidence |
| --- | --- | --- | --- |
| RB-101 | Done | Scope and limits | [Design](../DESIGN.md) |
| RB-201 | Done | Trace the [PRD example](PRD.md) through [data](DATABASE.md), [API](API_SPECIFICATION.md), [AI](AI_PIPELINE.md) and [scoring](SCORING_ENGINE.md) | [Synthetic walkthrough](EXAMPLE.md) traces linked IDs, two API pairs, Redis unresolved after Skip at 67%, rejection of invented scale and 10,000 users, and the expected export history. References checked. G01–G13 record open contracts and owner choices. Documentation only. |
| RB-202 | Queued | Review the stack and privacy choices with the owner | Mark agreed choices in [Decisions](DECISIONS.md), including provider and hosting constraints |
| RB-301 | Queued | Bootstrap the smallest runnable client and API | Document working startup commands and run a smoke test |
| RB-302 | Queued | Save one project privately | Reload succeeds and cross-account access fails |
| RB-401 | Queued | Render one synthetic project | One page, selectable text and correct clickable URL |
| RB-402 | Queued | Import, correct and approve a profile | Text PDF and DOCX pass. Empty or oversized files fail before AI use. |
| RB-501 | Queued | Analyze one pasted job | Classify mandatory, preferred and unclear terms with quotes |
| RB-601 | Queued | Match evidence and clarify | Reproduce the example and score with no model call |
| RB-701 | Queued | Generate and verify a draft | Reject invented metrics and test duplicate and timeout cases |
| RB-801 | Queued | Compare, edit and export | Restore prior revision and block overflow |
| RB-901 | Queued | Generate interview questions | Each question references the intended saved version |
| RB-1001 | Queued | Pilot verification | Record [release checks](TESTING.md) |

At handoff update the current stage, next task, state and evidence together. Split a row into smaller tasks if it cannot be reviewed in one change.
