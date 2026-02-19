# FORGE — Flexible, Operational Research & General Engineering

A domain-agnostic Data Scientist agent framework for [Claude Code](https://claude.ai/code). FORGE gives you a structured, repeatable agentic DS workflow that you can adapt to any domain in minutes — not days.

Built for the moment you join a new team, start a new project, or need to spin up a rigorous analytical workflow without starting from scratch.

---

## What It Does

FORGE runs a 7-agent pipeline that mirrors how a staff-level data scientist actually works:

```
User Question
    ↓
Orchestrator       → classifies your question, routes to the right pipeline
    ↓
Data Acquisition   → loads and normalizes your data (CSV, Excel, Parquet, JSON, SQL, REST)
    ↓
EDA Explorer       → finds patterns, builds hypotheses, takes a position on what the data means
    ↓
RED                → adversarial critique — finds flaws, unsupported claims, logic gaps
    ↓
JUDGE              → quality gate — passes or returns EDA for revision (max 1 re-run)
    ↓
Analysis Writer    → produces a structured deliverable + pipeline audit with cost/token tracking
```

Every output follows the same principle: **TLDR first, evidence second, caveats always**.

---

## Slash Commands

All pipelines now follow the same structure: `data_acq → eda → RED → JUDGE → writer`

| Command | What it does |
|---------|-------------|
| `/forge-predict` | "What will happen if X?" / "Which option performs better?" |
| `/forge-rank` | "Rank these by [metric]" / "Who is the best at X?" |
| `/forge-compare` | "Compare A vs B" / "What's the difference between X and Y?" |
| `/forge-impact` | "How did [event] affect [metric]?" / "What changed since [date]?" |
| `/forge-explore` | "What does the data say about...?" / Open-ended EDA |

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
├── CLAUDE.md                         ← Project config + placeholder setup guide
├── README.md                         ← You are here
│
├── forge/
│   └── repo/
│       └── agents/
│           ├── forge.md              ← Base persona: shared principles for all agents
│           ├── orchestrator.md       ← Routes questions to the right pipeline
│           ├── data_acquisition.md   ← Loads + normalizes data from any source
│           ├── eda_explorer.md       ← Exploratory analysis + hypothesis construction
│           ├── red.md                ← Adversarial EDA critique (BLOCKER/CONCERN/NOTE)
│           ├── judge.md              ← Quality gate: PASS or FAIL with re-run protocol
│           └── analysis_writer.md    ← Final deliverable + pipeline audit + cost tracking
│
├── .claude/
│   └── skills/
│       ├── forge-predict/SKILL.md
│       ├── forge-rank/SKILL.md
│       ├── forge-compare/SKILL.md
│       ├── forge-impact/SKILL.md
│       ├── forge-explore/SKILL.md
│       ├── red/SKILL.md
│       └── judge/SKILL.md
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
| **EDA Explorer** | `eda_explorer.md` | Explores data, builds stat-backed hypotheses (Claim/Evidence/Mechanism/Confidence/Rival), takes a position |
| **RED** | `red.md` | Adversarial reviewer — finds BLOCKERs, CONCERNs, and NOTEs in EDA before JUDGE sees it |
| **JUDGE** | `judge.md` | Quality gate — evaluates interpretability, evidence sufficiency, coherence, and actionability; issues PASS or FAIL |
| **Analysis Writer** | `analysis_writer.md` | Writes the final deliverable + a required Pipeline Audit block with agent flow DAG and cost/token tracking |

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

## Using FORGE in Cursor

FORGE is built for **Claude Code** and relies on two mechanisms that Cursor does not natively support:

1. **`.claude/skills/`** — Claude Code auto-registers these as slash commands. Cursor has no equivalent auto-discovery for this directory.
2. **`CLAUDE.md`** — Claude Code automatically injects this as project context at session start. Cursor does not read `CLAUDE.md` by default.

To use FORGE in Cursor, you need to bridge both gaps manually.

### Step 1: Add project rules

Cursor reads context from `.cursor/rules/` (one `.mdc` file per rule) or a legacy `.cursorrules` file at the project root. Create a rule that loads the FORGE framework:

**`.cursor/rules/forge.mdc`**
```
---
description: FORGE DS agent framework — load for all data analysis tasks
globs: ["**/*.py", "**/*.ipynb", "data/**", "output/**"]
alwaysApply: true
---

Load and follow the FORGE framework defined in CLAUDE.md and forge/repo/agents/.

Pipeline for every analysis question:
  data_acquisition → eda_explorer → RED → JUDGE → analysis_writer

Agent files are in forge/repo/agents/. Read the relevant agent file before each step.
Read forge/repo/agents/forge.md once at session start — all agents inherit its principles.

When the user asks a data analysis question, begin by classifying it using orchestrator.md,
then follow the pipeline in sequence.
```

### Step 2: Invoke agents manually

Cursor does not auto-register `.claude/skills/` slash commands. Instead, trigger pipelines by typing the intent directly in chat — Cursor will pick up the rule above and load the right agents.

**Works in Cursor:**
- `"Explore this dataset — what stands out?"` → Cursor loads FORGE rules → runs OPEN_EDA pipeline
- `"Rank products by revenue for Q3"` → runs RANKING pipeline
- `"Compare cohort A vs cohort B on conversion rate"` → runs COMPARISON pipeline

**Or paste a manual trigger in chat:**
```
Run the FORGE PREDICTION pipeline on this data. Start with data_acquisition.md,
then eda_explorer.md, then RED, then JUDGE, then analysis_writer.md.
Question: [your question here]
```

### Step 3: Model selection

FORGE works with any Claude model available in Cursor. For cost efficiency:
- Use **claude-3-5-haiku** for fast ranking or simple exploration tasks
- Use **claude-sonnet-4-5** or **claude-opus-4** for prediction, comparison, or impact analysis where hypothesis quality matters

### What you lose vs. Claude Code

| Feature | Claude Code | Cursor |
|---------|-------------|--------|
| Auto-registered slash commands | ✓ (`/forge-predict`, etc.) | ✗ (manual trigger) |
| `CLAUDE.md` auto-injection | ✓ | ✗ (requires `.cursor/rules/`) |
| Persistent memory across sessions | ✓ (via `/memory`) | ✗ |
| Python execution in-context | ✓ | Partial (via terminal) |

FORGE's agent logic, handoff contracts, and output templates work identically in both environments — only the activation mechanism differs.

---

## Origin

FORGE is the generalized version of [AI-Roma](https://github.com/cameronevanmiller), an NBA analytics agent system. The architecture, handoff formats, and writing standards are identical. The domain-specific content has been replaced with bracket placeholders.
