---
name: forge-rank
description: "Who is the best at X?" / "Top N [ENTITY] by [METRIC]." / "Rank by [METRIC]."
---

## Workflow
1. Read `forge/repo/agents/orchestrator.md`
2. Classify as **RANKING**
3. Run pipeline: `data_acquisition → eda_explorer → analysis_writer`
4. EDA focus: rank entities, identify outliers, flag insufficient data for any entity. Form hypotheses about what drives rank differentiation.
5. Writer uses the **RANKING** template.
