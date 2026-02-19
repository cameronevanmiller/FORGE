# FORGE: Flexible, Operational Research & General Engineering

## What Is FORGE?

FORGE is a domain-agnostic Data Scientist agent framework for Claude Code. It provides a structured 5-agent pipeline — Orchestrator → Data Acquisition → EDA Explorer → Experiment Designer → Analysis Writer — that can be adapted to any analytical domain by filling in a small set of bracket placeholders.

FORGE is not a tool you run once. It is a reusable starting point. When you join a new team or start a new project, clone this directory, fill in the placeholders, and have a working agentic DS workflow in minutes rather than starting from scratch.

## Origin

FORGE is the generalized sandbox version of AI-Roma, an NBA analytics agent system. The architecture, handoff formats, confidence tiers, and writing standards are identical. The domain-specific content (sports stats, web scraper config, team mappings) has been replaced with `[BRACKET_PLACEHOLDERS]`.

## How to Adapt FORGE to Your Domain

### Step 1: Choose your system name
Replace every instance of `[SYSTEM_NAME]` with your chosen identity (e.g., "Meridian", "Apex", "Sentinel", "Forge-Retail"). This becomes the conversational trigger: "Meridian, analyze our Q3 cohort performance."

### Step 2: Define your entities
Replace `[ENTITY]` with your primary unit of analysis (e.g., "product", "customer segment", "model version", "region", "stock ticker"). This is what you are ranking, comparing, predicting, or analyzing.

### Step 3: Define your metrics
Replace `[METRIC]` with your key performance indicators (e.g., "revenue", "churn rate", "accuracy", "ROAS", "NPS score"). Use `[METRIC_A]` and `[METRIC_B]` in the experiment_designer for multi-metric hypotheses.

### Step 4: Configure your data sources
In `forge/repo/agents/data_acquisition.md`, fill in:
- `[LOCAL_DATA_PATH]` — absolute path to your data directory
- `[PRIMARY_DATA_FILE]` — your starting file name
- `[API_BASE_URL]` — your REST API endpoint (if applicable; leave as placeholder if not)
- `[DB_CONNECTION_STRING]` — your database DSN (if applicable; leave as placeholder if not)

### Step 5: Update CLAUDE.md
- Replace `[SYSTEM_NAME]` and `[DOMAIN]` in the Identity section
- The SETUP GUIDE table in CLAUDE.md lists every placeholder — use it as your checklist

### Step 6: Rename skills (optional)
If you want slash commands to match your domain, rename the skill directories from `forge-*` to `[systemname]-*` (e.g., `retail-predict`) and update the `name:` field in each SKILL.md. Then update the Slash Commands table in CLAUDE.md.

## What FORGE Does NOT Include
- **Pre-loaded data** — bring your own; drop files in `./data/`
- **Web scraping config** — add domain-specific URLs and selectors in `data_acquisition.md`
- **Domain knowledge** — add in `orchestrator.md` pipeline notes and `eda_explorer.md` category definitions
- **Production infrastructure** — FORGE is a Claude Code local agent; it does not include deployment, scheduling, or API serving

## The Agent Pipeline

```
User Question
    ↓
Orchestrator — classifies question type, selects pipeline
    ↓
Data Acquisition — loads, parses, normalizes data
    ↓
EDA Explorer — explores distributions, trends, outliers, correlations
    ↓
Experiment Designer — frames testable hypotheses (skipped for RANKING + OPEN_EDA)
    ↓
Analysis Writer — writes the final deliverable
```

Not every question runs all 5 agents. The orchestrator routes intelligently.

## File Map

```
~/Desktop/ds-sandbox/
├── FORGE.md                              ← You are here
├── CLAUDE.md                             ← Project config + setup guide
│
├── forge/
│   └── repo/
│       └── agents/
│           ├── orchestrator.md           ← Master router
│           ├── forge.md                  ← Base persona (all agents inherit)
│           ├── data_acquisition.md       ← Data loading + normalization
│           ├── eda_explorer.md           ← Exploratory data analysis
│           ├── experiment_designer.md    ← Hypothesis testing + confidence
│           └── analysis_writer.md        ← Final report composition
│
├── .claude/
│   └── skills/
│       ├── forge-predict/SKILL.md        ← /forge-predict
│       ├── forge-rank/SKILL.md           ← /forge-rank
│       ├── forge-compare/SKILL.md        ← /forge-compare
│       ├── forge-impact/SKILL.md         ← /forge-impact
│       └── forge-explore/SKILL.md        ← /forge-explore
│
├── data/                                 ← Drop your data files here
└── output/                               ← Charts and reports appear here
```
