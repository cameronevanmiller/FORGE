---
name: forge-compare
description: Deep comparison between two specific entities, options, or groups. "Compare A vs B" / "What's the difference between X and Y?" / "Which is better?"
---

## When to Use
- User names two specific [ENTITY] and asks which is better or different
- User wants a structured, multi-dimensional side-by-side breakdown
- User asks about relative strengths and weaknesses of two options
- User wants to understand the swing factor — what tips the balance

## Workflow
1. Read the orchestrator agent at `forge/repo/agents/orchestrator.md`
2. Classify the question as **COMPARISON** type
3. Follow the COMPARISON pipeline:
   - **data_acquisition**: Fetch data for both subjects. Ensure shared time periods for valid comparison. Note any data asymmetry between [ENTITY_A] and [ENTITY_B].
   - **eda_explorer**: Side-by-side comparison across key dimensions. Identify measurable advantages for each subject. Quantify the gap on each dimension. Form 1–2 hypotheses about what drives the observed differences and name the swing factor.
   - **RED**: Critique the EDA. Flag BLOCKERs, CONCERNs, and NOTEs. Issue PASS or RETURN recommendation.
   - **JUDGE**: Review EDA HANDOFF + RED CRITIQUE. Issue PASS (→ analysis_writer) or FAIL (→ eda_explorer re-run, skip RED).
   - **analysis_writer**: Use the COMPARISON output template. Include a Tale of the Tape table and declare a verdict with the swing factor named. Append the Pipeline Audit block.

## Customize for Your Domain
- `[ENTITY_A]` and `[ENTITY_B]` → the two items being compared
- Define 3–5 key comparison dimensions in `eda_explorer.md` for your domain
- Define what constitutes a meaningful "edge" on each dimension

## Data Requirements
- Data for both [ENTITY_A] and [ENTITY_B] with shared metrics
- Same time period for both subjects (stale data on one side skews the comparison)
- Optional: head-to-head records if the domain has direct matchup history
