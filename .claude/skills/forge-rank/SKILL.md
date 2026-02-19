---
name: forge-rank
description: Rank entities by one or more metrics. "Who is the best at X?" / "Top N [ENTITY] by [METRIC]." Descriptive analysis — no hypothesis testing required.
---

## When to Use
- User asks to rank [ENTITY] by [METRIC]
- User asks "Who is the best/worst at X?"
- User wants a top-N list with clear methodology
- Rankings are the end goal, not a prediction or comparison

## Workflow
1. Read the orchestrator agent at `forge/repo/agents/orchestrator.md`
2. Classify the question as **RANKING** type
3. Follow the RANKING pipeline:
   - **data_acquisition**: Load [ENTITY]-level data with all relevant [METRIC] columns. Ensure consistent time window for fair comparison.
   - **eda_explorer**: Rank [ENTITY] by the relevant metrics. Identify outliers (clear leaders and laggards). Flag any [ENTITY] with insufficient data for reliable ranking. Form 1–2 hypotheses about what drives rank differentiation.
   - **RED**: Critique the EDA. Flag BLOCKERs, CONCERNs, and NOTEs. Issue PASS or RETURN recommendation.
   - **JUDGE**: Review EDA HANDOFF + RED CRITIQUE. Issue PASS (→ analysis_writer) or FAIL (→ eda_explorer re-run, skip RED).
   - **analysis_writer**: Use the RANKING output template. Include methodology and notable omissions. Append the Pipeline Audit block.

## Customize for Your Domain
- `[ENTITY]` → your unit of analysis (e.g., "salesperson", "product SKU", "marketing channel")
- `[METRIC]` → the metric(s) to rank by (e.g., "total revenue", "conversion rate", "NPS score")
- Define your ranking methodology in `eda_explorer.md` for your domain

## Data Requirements
- [ENTITY]-level data with [METRIC] columns
- Historical benchmarks for context (optional but recommended for "notable omissions" section)
- Minimum recommended: [ENTITY] records covering the same time window
