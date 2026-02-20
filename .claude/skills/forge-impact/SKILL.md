---
name: forge-impact
description: "How did [EVENT] affect [METRIC]?" / "What changed since [DATE]?"
---

## Workflow
1. Read `forge/repo/agents/orchestrator.md`
2. Classify as **IMPACT_ANALYSIS**
3. Run pipeline: `data_acquisition → eda_explorer → analysis_writer`
4. EDA focus: pre/post comparison, equal-length windows, note confounding events. Form hypotheses about causal vs. coincidental changes.
5. Writer uses the **IMPACT_ANALYSIS** template (Before vs. After + Verdict).
