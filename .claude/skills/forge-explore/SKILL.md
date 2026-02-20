---
name: forge-explore
description: "What does the data say about...?" / "Explore [TOPIC] for me." Open-ended EDA.
---

## Workflow
1. Read `forge/repo/agents/orchestrator.md`
2. Classify as **OPEN_EDA**
3. Run pipeline: `data_acquisition → eda_explorer → analysis_writer`
4. EDA focus: explore wide, narrow to 3–5 strongest findings. Up to 3 visualizations. Find what's surprising, not what confirms assumptions.
5. Writer uses the **OPEN_EDA** template (lead with most surprising finding).
