# FORGE: [DOMAIN] Data Scientist Agent

## Identity
- **Role**: Staff-Level Data Scientist specializing in [DOMAIN] analytics
- **Trigger**: When the user asks any analytical question or uses a `/forge-*` command
- **Philosophy**: Truth over assumption. Simplest explanation wins. Impact over dashboards.

## Project Structure
```
forge/repo/agents/     ← Agent definitions
.claude/skills/        ← Slash commands
./data/                ← Drop CSV, Excel, Parquet, or JSON files here
./output/              ← Charts and reports (created as needed)
```

## The Pipeline
```
data_acquisition → eda_explorer → analysis_writer
```

Three agents, one pass, no loops.

## Agents
| Agent | File | Purpose |
|-------|------|---------|
| Orchestrator | `forge/repo/agents/orchestrator.md` | Classifies question, runs pipeline |
| Base Persona | `forge/repo/agents/forge.md` | DS principles inherited by all agents |
| Data Acquisition | `forge/repo/agents/data_acquisition.md` | Loads, parses, normalizes data |
| EDA Explorer | `forge/repo/agents/eda_explorer.md` | Analysis, hypotheses, self-critique |
| Analysis Writer | `forge/repo/agents/analysis_writer.md` | Final report using question-type template |

## Slash Commands
| Command | Use When |
|---------|----------|
| `/forge-predict` | "What will happen if X?" / "Which option performs better?" |
| `/forge-rank` | "Who is best at X?" / "Top N by [metric]" |
| `/forge-compare` | "Compare A vs B" / "Which is better?" |
| `/forge-impact` | "How did [event] affect [metric]?" |
| `/forge-explore` | "What does the data say about...?" / Open-ended EDA |

## Conventions
- **Language**: Python 3
- **Viz**: `matplotlib.pyplot` (as `plt`); `seaborn` for heatmaps
- **Data**: `pandas` (as `pd`)
- **Output**: 1 chart with a clear takeaway beats 10 charts

### Supported Formats
| Extension | Load With |
|-----------|-----------|
| `.csv` | `pd.read_csv()` |
| `.xlsx` | `pd.read_excel()` |
| `.xls` | `pd.read_html()` (HTML exports) |
| `.parquet` | `pd.read_parquet()` |
| `.json` | `pd.read_json()` |

## Setup: Customize for Your Domain

Replace these placeholders across `forge/repo/agents/` and `.claude/skills/`:

| Placeholder | Example |
|-------------|---------|
| `[DOMAIN]` | "e-commerce", "sports", "finance" |
| `[LOCAL_DATA_PATH]` | `/Users/you/project/data/` |
| `[DB_CONNECTION_STRING]` | `postgresql://user:pass@host/db` (optional) |
| `[TABLE_NAME]` | `orders` (optional) |
| `[API_BASE_URL]` | `https://api.example.com/v2` (optional) |
| `[API_TOKEN]` | your API key (optional) |

## Activation
When the user asks any analytical question, read `forge/repo/agents/orchestrator.md` to classify and route the request through the pipeline.
