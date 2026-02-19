---
name: forge-impact
description: Before/after impact analysis for a change, event, or intervention. "How did [EVENT] affect [METRIC]?" / "What changed since [DATE]?"
---

## When to Use
- User asks how a specific event or change affected a metric
- User wants to understand impact since a specific date or intervention
- User wants a natural experiment framing with pre/post comparison
- The event date is known or derivable from the data

## Workflow
1. Read the orchestrator agent at `forge/repo/agents/orchestrator.md`
2. Classify the question as **IMPACT_ANALYSIS** type
3. Follow the IMPACT_ANALYSIS pipeline:
   - **data_acquisition**: Identify the event date. Fetch data covering pre-event and post-event windows (equal-length windows when possible). Calculate averages for both periods.
   - **eda_explorer**: Before/after statistical comparison across all key [METRIC] columns. Note concurrent changes or events in the same window that could confound the result. Form 1–2 hypotheses about causal vs. coincidental changes, with explicit rival explanations.
   - **RED**: Critique the EDA. Flag BLOCKERs, CONCERNs, and NOTEs. Issue PASS or RETURN recommendation.
   - **JUDGE**: Review EDA HANDOFF + RED CRITIQUE. Issue PASS (→ analysis_writer) or FAIL (→ eda_explorer re-run, skip RED).
   - **analysis_writer**: Use the IMPACT_ANALYSIS output template. Quantify the delta. State confidence and primary caveat. Append the Pipeline Audit block.

## Customize for Your Domain
- `[EVENT]` → the change or intervention being analyzed (e.g., "price change", "feature launch", "policy update")
- `[METRIC]` → the KPI(s) to measure impact on
- Event date must be provided by the user or derivable from the data — ask if unclear

## Data Requirements
- Time-series data with a `[DATE_COLUMN]` column spanning both pre- and post-event periods
- Minimum recommended: 2 weeks of data on each side of the event date (more is better)
- Supplemental context data for confound control (e.g., seasonality benchmarks, market-level data)
