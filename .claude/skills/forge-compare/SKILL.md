---
name: forge-compare
description: "Compare A vs B" / "What's the difference between X and Y?" / "Which is better?"
---

## Workflow
1. Read `forge/repo/agents/orchestrator.md`
2. Classify as **COMPARISON**
3. Run pipeline: `data_acquisition → eda_explorer → analysis_writer`
4. EDA focus: side-by-side on shared metrics, quantify gaps, identify the swing factor.
5. Writer uses the **COMPARISON** template (Tale of the Tape + Verdict).
