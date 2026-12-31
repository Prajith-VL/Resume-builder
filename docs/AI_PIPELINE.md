# Proposed AI workflow

1. Parse imported text and links locally. Show uncertain fields for confirmation. Keep personal details out of provider requests.
2. Check consent and reserve the maximum allowed cost before model use. Treat job and resume text as data. Require structured outputs and validate them before saving.
3. Extract requirements with exact source quotes. Compare against approved facts. Ask for clarification when it can change the result. Allow Skip.
4. Select projects with supported matches first. Send only relevant facts and opaque IDs to the writer. Return each bullet with supporting IDs.
5. Verify that referenced facts support the wording, including numbers, ownership and dates. A matching ID alone is insufficient. Flag unsupported wording and keep it out of exports.
6. Calculate coverage with [fixed rules](SCORING_ENGINE.md), restore contact links locally and show the change history. Generate interview questions from the approved version.

Save prompt version, model identifier, checkpoint, cost and elapsed time without raw content in logs. Apply [retry limits](../DESIGN.md) across a generation. Use deterministic synthetic responses until live processing is approved.
