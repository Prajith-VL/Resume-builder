# Coverage and project ranking

**Accepted for V1 under D4, D12 and the RB-202B owner amendment.** Coverage measures evidence for job requirements. Project ranking orders candidates for inclusion. Eligibility reports separate conditions. None predicts an employer's ATS result.

## Requirement coverage · R3–R5

Use the job's exact wording to classify each distinct requirement. Deduplicate equivalent requirements. Mandatory items have weight **2** and preferred items **1**. Display ambiguous, optional and eligibility-only items separately and exclude them from both sums. An unknown match for a scored requirement stays in the denominator.

| Match | Credit | Evidence shown to the user |
| --- | ---: | --- |
| Strong | 1.0 | Approved evidence supports the full requirement |
| Partial | 0.5 | Evidence supports only part. Identify the supported portion and the remaining gap |
| Missing | 0 | No supporting evidence found in the reviewed input |
| Unknown | 0 | Unconfirmed or unresolved, including a skipped clarification |

Calculate **100 × sum(weight × credit) / sum(weight)**. Round once to the nearest whole percent. If there are no scored requirements, display “Insufficient information”. Never award credit for repetition, recommendations or unsupported wording.

- **Profile coverage** uses all approved facts in the selected profile revision.
- **Resume coverage** uses only supported information visible in the selected resume revision. Keep the same requirements and denominator when comparing versions.
- **Eligibility** compares separately quoted conditions with confirmed facts. Show satisfied conditions, conflicts and unknowns independently. A conflict cannot change either percentage. Missing evidence cannot establish eligibility.
- Report parsing checks as pass or fail and readability issues as editing suggestions outside coverage.

### Compound and repeated requirements

Split AND into independently scored requirements with the applicable priority. Count an OR group once at the strongest qualifying alternative's credit. Deduplicate equivalent requirements before totaling weights, even across repeated sentences. Do not add a second contribution for equivalent wording. Keep eligibility conditions outside these groups. Preserve source quotes and flag ambiguous interpretations for review.

### Worked cases

| Case | Calculation | Expected result |
| --- | --- | --- |
| [RB-201](EXAMPLE.md) Python Strong, Redis Missing | 100 × (2 × 1 + 1 × 0) / 3 | 67% |
| Redis skipped, now Unknown | 100 × (2 × 1 + 1 × 0) / 3 | 67%, unresolved |
| Python Partial, Redis Strong | 100 × (2 × 0.5 + 1 × 1) / 3 | 67%, different evidence |
| Python Partial, Redis Unknown | 100 × (2 × 0.5 + 1 × 0) / 3 | 33% |
| Draft omits both skills | 100 × 0 / 3 | 0% resume coverage, original profile remains 67% |
| Mandatory Python AND SQL, Strong and Partial | 100 × (2 × 1 + 2 × 0.5) / 4 | 75% |
| Mandatory Python OR Java, Partial and Strong | 100 × (2 × max(0.5, 1)) / 2 | 100%, one group |
| Preferred Redis OR Memcached, Partial and Missing | 100 × (1 × max(0.5, 0)) / 1 | 50% |
| Python mandatory twice plus equivalent wording, Redis preferred Missing | 100 × (2 × 1 + 1 × 0) / 3 | 67%, one Python contribution |
| Graduation year only | No scored denominator | Insufficient information, still report eligibility |

For the original case, adding the verified Python bullet restores resume coverage to 67%. A repeated Python bullet adds nothing. Changing the candidate's expected graduation from 2028 to 2027 changes the eligibility result alone.

## Project ranking · D12

Use these **accepted initial V1 weights** to explain which projects best support the job. Evaluate only documented or explicitly confirmed contributions. A missing outcome does not justify inventing a metric.

| Factor | Weight | Evidence to examine |
| --- | ---: | --- |
| Technology relevance | 35% | Technologies used in the project that match the job |
| Responsibility alignment | 25% | Work performed that relates to the role's duties |
| Technical depth | 15% | Supported design or implementation detail |
| Demonstrated outcomes | 10% | Documented results, including supported qualitative results |
| Individual contribution | 10% | What the candidate personally did |
| Recency | 5% | Confirmed project dates |
| **Total** | **100%** | Separate from requirement coverage |

For an arithmetic check only, take comparable factor values of 1, 1, 0.5, 0, 1 and 0.5 in table order. The weighted result is 35 + 25 + 7.5 + 0 + 10 + 2.5 = **80 out of 100**. These illustrative inputs do not define a rating rubric or a selection threshold.

### Ranking ties

For equal weighted totals compare mandatory requirement coverage first, then supporting evidence strength, then recency, then stable project identifier. Prefer higher coverage, stronger evidence and more recent work. Use a consistent identifier order as the final deterministic fallback.

For example, two projects score 80. Covering two mandatory items beats one regardless of date. With coverage tied, stronger support wins. With support also tied, the more recent project wins. If all three comparisons tie, an illustrative ascending identifier order places project A01 ahead of A02 even if the input order reverses. The evidence-strength rubric and identifier ordering convention need technical specification.

Explain the contribution of each factor with evidence. Ranking cannot validate a claim, change eligibility or add coverage on its own. Evaluate future changes against synthetic cases and version the weights so earlier selections remain explainable. G08 still needs reproducible factor inputs, requirement equivalence tests and version bindings. See the [decision log](DECISIONS.md) and [verification plan](TESTING.md).
