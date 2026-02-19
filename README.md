# FORGE — Flexible, Operational Research & General Engineering

A domain-agnostic Data Scientist agent framework for [Claude Code](https://claude.ai/code). FORGE gives you a structured, repeatable agentic DS workflow that you can adapt to any domain in minutes — not days.

Built for the moment you join a new team, start a new project, or need to spin up a rigorous analytical workflow without starting from scratch.

---

## What It Does

FORGE runs a 5-agent pipeline that mirrors how a staff-level data scientist actually works:

```
User Question
    ↓
Orchestrator       → classifies your question, routes to the right pipeline
    ↓
Data Acquisition   → loads and normalizes your data (CSV, Excel, Parquet, JSON, SQL, REST)
    ↓
EDA Explorer       → finds patterns, outliers, trends, and correlations
    ↓
Experiment Designer → frames testable hypotheses with confidence tiers (skipped for rankings/exploration)
    ↓
Analysis Writer    → produces a structured, readable deliverable
```

Every output follows the same principle: **TLDR first, evidence second, caveats always**.

---

## Slash Commands

| Command | What it does | Pipeline |
|---------|-------------|----------|
| `/forge-predict` | "What will happen if X?" / "Which option performs better?" | Full 4-agent |
| `/forge-rank` | "Rank these by [metric]" / "Who is the best at X?" | 3-agent (no experiment) |
| `/forge-compare` | "Compare A vs B" / "What's the difference between X and Y?" | Full 4-agent |
| `/forge-impact` | "How did [event] affect [metric]?" / "What changed since [date]?" | Full 4-agent |
| `/forge-explore` | "What does the data say about...?" / Open-ended EDA | 3-agent (no experiment) |

You can also trigger FORGE conversationally once you've set your system name: `"[SYSTEM_NAME], analyze our Q3 cohort performance."`

---

## Quickstart

### 1. Clone the repo
```bash
git clone git@github.com:cameronevanmiller/FORGE.git
cd FORGE
```

### 2. Open as a Claude Code project
```bash
claude .
```

### 3. Fill in your domain placeholders

Open `CLAUDE.md` and find the **SETUP GUIDE** section. It lists all 17 bracket placeholders. Do a search-and-replace across the project:

| Placeholder | Replace With | Example |
|-------------|-------------|---------|
| `[SYSTEM_NAME]` | Your agent's name | `Meridian` |
| `[DOMAIN]` | Your subject area | `e-commerce` |
| `[ENTITY]` | Primary unit of analysis | `product SKU` |
| `[METRIC]` | Key performance indicator | `conversion rate` |
| `[LOCAL_DATA_PATH]` | Absolute path to your data | `/Users/you/project/data/` |
| `[PRIMARY_DATA_FILE]` | Starting data filename | `sales_q1.csv` |

The full placeholder table (17 total) lives in `CLAUDE.md → SETUP GUIDE`.

### 4. Drop your data in `./data/`

FORGE supports CSV, Excel (`.xlsx`), Parquet, and JSON out of the box. SQL and REST API connection strings are placeholders in `forge/repo/agents/data_acquisition.md` — fill them in if your project uses a database or API.

### 5. Run your first analysis
```
/forge-explore
```

---

## File Structure

```
FORGE/
├── FORGE.md                          ← Full customization walkthrough (start here)
├── CLAUDE.md                         ← Project config + placeholder setup guide
├── README.md                         ← You are here
│
├── forge/
│   └── repo/
│       └── agents/
│           ├── forge.md              ← Base persona: shared principles for all agents
│           ├── orchestrator.md       ← Routes questions to the right pipeline
│           ├── data_acquisition.md   ← Loads + normalizes data from any source
│           ├── eda_explorer.md       ← Exploratory analysis; max 3 charts
│           ├── experiment_designer.md← Hypothesis testing + confidence tiers
│           └── analysis_writer.md    ← Final deliverable in 5 output templates
│
├── .claude/
│   └── skills/
│       ├── forge-predict/SKILL.md
│       ├── forge-rank/SKILL.md
│       ├── forge-compare/SKILL.md
│       ├── forge-impact/SKILL.md
│       └── forge-explore/SKILL.md
│
├── data/                             ← Drop your data files here
└── output/                           ← Charts and reports are saved here
```

---

## Agent Roles

| Agent | File | Job |
|-------|------|-----|
| **Base Persona** | `forge.md` | Defines shared principles all agents inherit: confidence tiers, evidence standards, anti-patterns |
| **Orchestrator** | `orchestrator.md` | Classifies questions into 5 types and routes to the right pipeline |
| **Data Acquisition** | `data_acquisition.md` | Loads, validates, and normalizes data; produces a structured handoff |
| **EDA Explorer** | `eda_explorer.md` | Audits data quality, explores distributions/trends/correlations, produces max 3 charts |
| **Experiment Designer** | `experiment_designer.md` | Frames hypotheses using 4 generic experiment types; assigns HIGH/MEDIUM/LOW confidence |
| **Analysis Writer** | `analysis_writer.md` | Writes the final deliverable using the appropriate output template |

---

## Output Templates

Every analysis type has a prescribed format. The writer always leads with a **TLDR** and closes with **What Could Change This**.

- **PREDICTION** — Tiered predictions (HIGH / MEDIUM / WATCH LIST) with evidence
- **RANKING** — Ordered list with methodology and notable omissions
- **COMPARISON** — Tale of the Tape table + verdict with swing factor named
- **IMPACT_ANALYSIS** — Before/After table + net assessment with confidence
- **OPEN_EDA** — Key findings + "So What?" section

---

## Adapting FORGE to a New Domain

FORGE is designed to be forked and customized. The full walkthrough is in `FORGE.md`, but the short version:

1. **Name your system** — replace `[SYSTEM_NAME]` everywhere
2. **Define your entity** — replace `[ENTITY]` with what you analyze (products, customers, models, etc.)
3. **Define your metrics** — replace `[METRIC]` with your KPIs
4. **Configure data sources** — fill in `[LOCAL_DATA_PATH]` and optionally `[DB_CONNECTION_STRING]` / `[API_BASE_URL]`
5. **Update CLAUDE.md** — set `[SYSTEM_NAME]` and `[DOMAIN]` in the Identity section
6. **Rename skills (optional)** — rename `forge-*` directories to `[yourname]-*` for cleaner slash commands

---

## Design Principles

Inherited from the base persona (`forge.md`) and applied across all agents:

- **Truth-seeking over assumption** — state unknowns explicitly, never fill gaps with guesses
- **Occam's Razor** — the simplest explanation that fits the data wins
- **Impact over dashboards** — one actionable insight beats ten decorative charts
- **Confidence tiers on everything** — HIGH / MEDIUM / LOW with justification required on all forward-looking claims
- **TLDR first, always** — a non-technical reader gets 80% of the story from the first sentence

---

## Origin

FORGE is the generalized version of [AI-Roma](https://github.com/cameronevanmiller), an NBA analytics agent system. The architecture, handoff formats, and writing standards are identical. The domain-specific content has been replaced with bracket placeholders.
