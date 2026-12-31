# Proposed scoring rules

Measure evidence coverage and resume coverage separately. Neither predicts an employer’s ATS result.

- Deduplicate equivalent requirements. Assign mandatory items weight 2 and preferred items weight 1. Display ambiguous, optional and eligibility items separately.
- Give supported items 1, partial items 0.5 and missing or unconfirmed items 0. Show unconfirmed separately from missing.
- Score = 100 × sum(weight × credit) / sum(weight). Round once to the nearest whole percent. With zero eligible requirements show “Insufficient information”.
- Profile coverage uses all approved facts. Resume coverage uses only supported information visible in that resume. Keep the same requirements and denominator when comparing versions.
- Show eligibility conflicts independently. Report parsing checks as pass or fail and readability as specific editing suggestions.

**Example.** Mandatory Python is supported and preferred Redis is unresolved. Profile coverage is 2/3, rounded to 67%. A draft omitting both has 0% resume coverage. Adding the supported Python bullet brings it to 67%. Repeating Python changes nothing.
