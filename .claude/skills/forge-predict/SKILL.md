---
name: forge-predict
description: Run a full FORGE analytical pipeline for prediction questions. "What will happen if X?" / "Which option will perform better?" / "Who is most likely to achieve [OUTCOME]?"
---

## When to Use
- User asks what outcome is most likely for [ENTITY]
- User asks which option, segment, or candidate will perform best
- User wants a forward-looking forecast with confidence tiers
- Default skill when the question is predictive in nature

## Workflow
1. Read the orchestrator agent at `forge/repo/agents/orchestrator.md`
2. Classify the question as **PREDICTION** type
3. Follow the PREDICTION pipeline:
   - **data_acquisition**: Load [PRIMARY_DATA_FILE] from [LOCAL_DATA_PATH]. Normalize schema. Add [ENTITY_GROUP] column if a natural grouping variable exists.
   - **eda_explorer**: Identify statistical dimensions most separating [ENTITY] candidates. Focus on what separates leaders from the field. Produce 1–2 visualizations. Form 1–2 hypotheses with Claim / Evidence / Mechanism / Confidence / Rival explanation — take a position on who leads and why.
   - **RED**: Critique the EDA. Flag BLOCKERs, CONCERNs, and NOTEs. Issue PASS or RETURN recommendation.
   - **JUDGE**: Review EDA HANDOFF + RED CRITIQUE. Issue PASS (→ analysis_writer) or FAIL (→ eda_explorer re-run, skip RED).
   - **analysis_writer**: Use the PREDICTION output template. Produce a tiered prediction (HIGH / MEDIUM / WATCH LIST). Append the Pipeline Audit block.

## Customize for Your Domain
Replace these placeholders before first use:
- `[LOCAL_DATA_PATH]` → absolute path to your data directory
- `[PRIMARY_DATA_FILE]` → your main data file name
- `[ENTITY]` → your unit of analysis (e.g., "product", "customer segment", "model version")
- `[ENTITY_GROUP]` → natural grouping variable (e.g., "region", "category")
- `[OUTCOME]` → what you are predicting (e.g., "top-quartile revenue next quarter")
- `[METRIC]` → your primary performance indicator

## Data Requirements
- [ENTITY]-level data with [METRIC] columns covering multiple time periods
- Historical data for precedent testing (the more periods, the stronger the case)
- Supplemental sources if applicable: [API_BASE_URL] or [DB_CONNECTION_STRING]
