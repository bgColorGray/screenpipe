---
name: screenpipe-digest-eval
description: Evaluate a deep Screenpipe daily report with a fixed 5-dimension rubric and PASS/FAIL gate. Use when validating digest quality, acceptance checks, or spawn-agent evaluation workflows.
---

# Screenpipe Digest Eval

Score deep report outputs consistently with a strict rubric.

## Inputs

- `/tmp/screenpipe-digest-deep.md`
- `/tmp/screenpipe-digest-deep.json`
- Optional local DB baseline (see `references/baseline-sql.md`)

## Rubric

- Coverage (20)
- Factual Accuracy (20)
- Structure Completeness (20)
- Insight Depth (20)
- Actionability (20)

Gate rule: `total >= 80 and no dimension is 0`.

## Procedure

1. Read `scoreInput`, `coverage`, `warnings`, `tables`, `claims`, `evidence`.
2. Check coverage/factual consistency against baseline signals.
3. Score each rubric dimension from 0 to 20.
4. Sum total score and apply gate.
5. Output repair checklist when gate fails.

## Output Format

```markdown
## Digest Evaluation

| Dimension | Score | Reason |
| --- | ---: | --- |
| Coverage | 18 | ... |
| Factual Accuracy | 17 | ... |
| Structure Completeness | 20 | ... |
| Insight Depth | 16 | ... |
| Actionability | 15 | ... |

- Total: 86 / 100
- Gate: PASS (>=80 and no zero dimension)

### Repair Checklist (if FAIL)
- [ ] ...
- [ ] ...
```

## Main-agent Acceptance

1. Spawn child agent to run `screenpipe-digest-deep`.
2. Wait for markdown + json outputs.
3. Score with this skill and publish PASS/FAIL with reasons.
