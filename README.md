# FORGE — Flexible, Operational Research & General Engineering

A domain-agnostic Data Scientist agent framework for [Claude Code](https://claude.ai/code). Drop your data, fill in a few placeholders, and get a structured DS workflow in minutes.

---

## What It Does

FORGE runs a 3-agent pipeline that mirrors how a data scientist actually works:

```
User Question
    ↓
Orchestrator       → classifies your question, picks the right output template
    ↓
Data Acquisition   → loads and normalizes your data (CSV, Excel, Parquet, JSON, SQL, REST)
    ↓
EDA Explorer       → finds patterns, builds hypotheses, self-critiques before handing off
    ↓
Analysis Writer    → produces a structured deliverable (TLDR first, evidence second, caveats always)
```

---

## Slash Commands

| Command | What it does |
|---------|-------------|
| `/forge-predict` | "What will happen if X?" / "Which option performs better?" |
| `/forge-rank` | "Rank these by [metric]" / "Who is the best at X?" |
| `/forge-compare` | "Compare A vs B" / "What's the difference?" |
| `/forge-impact` | "How did [event] affect [metric]?" |
| `/forge-explore` | "What does the data say about...?" / Open-ended EDA |

---

## Quickstart

### 1. Clone and open
```bash
git clone git@github.com:cameronevanmiller/FORGE.git
cd FORGE
claude .
```

### 2. Fill in placeholders

Open `CLAUDE.md` and replace these across the project:

| Placeholder | Example |
|-------------|---------|
| `[DOMAIN]` | `e-commerce` |
| `[LOCAL_DATA_PATH]` | `/Users/you/project/data/` |

Optional: `[DB_CONNECTION_STRING]`, `[TABLE_NAME]`, `[API_BASE_URL]`, `[API_TOKEN]`

### 3. Drop data in `./data/`

Supports CSV, Excel (`.xlsx`), Parquet, and JSON.

### 4. Run
```
/forge-explore
```

---

## File Structure

```
FORGE/
├── CLAUDE.md                         ← Project config + setup guide
├── README.md
│
├── forge/repo/agents/
│   ├── forge.md                      ← Base persona: shared principles
│   ├── orchestrator.md               ← Routes questions to pipeline
│   ├── data_acquisition.md           ← Loads + normalizes data
│   ├── eda_explorer.md               ← Analysis + hypotheses + self-critique
│   └── analysis_writer.md            ← Final deliverable
│
├── .claude/skills/
│   ├── forge-predict/SKILL.md
│   ├── forge-rank/SKILL.md
│   ├── forge-compare/SKILL.md
│   ├── forge-impact/SKILL.md
│   └── forge-explore/SKILL.md
│
├── data/                             ← Your data files
└── output/                           ← Charts and reports
```

---

## Output Templates

Every analysis type leads with a **TLDR** and closes with honesty about what could change the conclusion.

- **PREDICTION** — Tiered predictions (HIGH / MEDIUM / WATCH LIST)
- **RANKING** — Ordered list with methodology and notable omissions
- **COMPARISON** — Tale of the Tape table + verdict with swing factor
- **IMPACT_ANALYSIS** — Before/After table + causality assessment
- **OPEN_EDA** — Key findings + "So What?"

---

## Using FORGE in Cursor

FORGE is built for Claude Code. To use in Cursor:

1. Create `.cursor/rules/forge.mdc` with `alwaysApply: true` that points to `CLAUDE.md` and the agent files
2. Trigger pipelines by asking questions directly — Cursor will pick up the rules
3. Agent logic and output templates work identically; only the activation mechanism differs

---

## Origin

FORGE is the generalized version of [AI-Roma](https://github.com/cameronevanmiller), an NBA analytics agent system.
