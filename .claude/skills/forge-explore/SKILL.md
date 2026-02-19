---
name: forge-explore
description: Free-form exploratory data analysis for any question that does not fit neatly into predictions, rankings, comparisons, or impact analysis. "What does the data say about...?" / "Explore [TOPIC] for me."
---

## When to Use
- User asks a creative or open-ended question about the data
- User wants to explore a metric, trend, or pattern without a predefined frame
- User says "explore", "dig into", "what does the data say about...", or "show me what's interesting"
- Catch-all for questions that don't fit `/forge-predict`, `/forge-rank`, `/forge-compare`, or `/forge-impact`

## Workflow
1. Read the orchestrator agent at `forge/repo/agents/orchestrator.md`
2. Classify the question as **OPEN_EDA** type
3. Follow the OPEN_EDA pipeline (experiment_designer is **skipped by default**):
   - **data_acquisition**: Determine what data the question requires. Load accordingly from `[LOCAL_DATA_PATH]`. If the question is ambiguous about what data is needed, ask the user ONE clarifying question.
   - **eda_explorer**: Full exploratory scope. Explore wide, then narrow to the 3–5 strongest findings. Up to 3 visualizations. The goal is to find what's surprising, not to confirm assumptions.
   - **analysis_writer**: Use the OPEN_EDA output template. Lead with the most surprising finding. End with "So What?" — where should the user look next?
   - **NOTE**: If EDA surfaces a clear, testable hypothesis worth formalizing, add `experiment_designer` to the pipeline and notify the user.

## Customize for Your Domain
- No domain-specific customization required for this skill — it is intentionally open-ended
- Ensure `[LOCAL_DATA_PATH]` is configured in `data_acquisition.md`
- Optionally add domain-specific EDA heuristics to `eda_explorer.md` so the explorer knows what questions to ask first

## Data Requirements
- Varies by question — determined at runtime
- Start with local files in `[LOCAL_DATA_PATH]`
- Supplement from `[API_BASE_URL]` or `[DB_CONNECTION_STRING]` as needed
