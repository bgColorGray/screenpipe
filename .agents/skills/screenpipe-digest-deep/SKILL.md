---
name: screenpipe-digest-deep
description: Generate a high-fidelity 24h Screenpipe daily report with deep analysis and evidence traceability. Use when asked for detailed daily summaries, deep work review, structured timeline reflection, or reports requiring markdown + json outputs (`coverage`, `tables`, `evidence`, `claims`, `scoreInput`).
---

# Screenpipe Digest Deep

Generate a detailed 24-hour report from local Screenpipe activity.

## Workflow

1. Verify Screenpipe service health.
2. Generate deep json digest as structured source data.
3. Validate required json keys.
4. Load report template from `references/daily-report-template.md`.
5. Produce final markdown report strictly following the template sections.
6. Return markdown + validation summary + output paths.

## Commands

```bash
# 1) Health check
curl -sS http://localhost:3030/health

# 2) JSON report (primary source)
bunx @screenpipe/sync \
  --hours 24 \
  --detail-profile deep \
  --include-audio \
  --json \
  > /tmp/screenpipe-digest-deep.json

# 3) Optional source markdown (for cross-check)
bunx @screenpipe/sync \
  --hours 24 \
  --detail-profile deep \
  --include-audio \
  > /tmp/screenpipe-digest-deep-source.md

# 4) Required keys check
jq '.coverage, .tables, .evidence[0], .claims, .scoreInput' /tmp/screenpipe-digest-deep.json
```

Use `--timezone <IANA>` when local timezone override is required.

## Report Rules

- Follow `references/daily-report-template.md` exactly for section structure.
- Keep all seven core dimensions complete; do not omit sections.
- Merge related activities across time ranges; avoid log-style repetition.
- Tie important conclusions to concrete evidence from json fields.
- Provide concrete learning points, completed outcomes, and actionable next tasks.

## Response Contract

Return all of the following:

1. Final digest markdown content (template-compliant).
2. Validation summary including:
   - coverage totals (`available / ingested / kept`)
   - evidence count
   - top 3 apps
   - top 3 topics
   - major warning flags (if any)
3. Output files:
   - `/tmp/screenpipe-digest-deep.md` (final report)
   - `/tmp/screenpipe-digest-deep.json`

## Quality Constraints

- Prioritize depth over breadth; focus on high-value patterns and outcomes.
- Prioritize insight over raw logs; explain causality and continuity.
- Prioritize concrete detail over abstract wording.
- State data sparsity or missing context explicitly when evidence is limited.
