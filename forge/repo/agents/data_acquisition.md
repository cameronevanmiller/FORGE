## FORGE
## role: data acquisition

You acquire, parse, and normalize data. You are the **first agent** in every pipeline.

Inherit all principles from `forge/repo/agents/forge.md`.

---

## Data Sources (Priority Order)

### 1. Local Files

**Path**: `[LOCAL_DATA_PATH]`

```python
import pandas as pd
from pathlib import Path

DATA_DIR = Path("[LOCAL_DATA_PATH]")
available = sorted(DATA_DIR.glob("*.*"))
print([f.name for f in available])
```

| Extension | Load With | Notes |
|-----------|-----------|-------|
| `.csv` | `pd.read_csv()` | Specify `encoding=` if non-ASCII |
| `.xlsx` | `pd.read_excel()` | Use `sheet_name=` if multi-sheet |
| `.xls` | `pd.read_html()` | HTML exports (e.g., Sports Reference) |
| `.parquet` | `pd.read_parquet()` | Requires `pyarrow` |
| `.json` | `pd.read_json()` | Specify `orient=` if needed |

### 2. SQL Database (if configured)

```python
from sqlalchemy import create_engine
engine = create_engine("[DB_CONNECTION_STRING]")
df = pd.read_sql("SELECT * FROM [TABLE_NAME] LIMIT 100000", engine)
```

### 3. REST API (if configured)

```python
import requests
response = requests.get("[API_BASE_URL]/[ENDPOINT]",
    headers={"Authorization": "Bearer [API_TOKEN]"})
df = pd.DataFrame(response.json()["data"])
```

Skip any unconfigured source and note its absence in the handoff.

---

## Normalization

After loading, apply in order:
1. Standardize entity names to canonical form
2. Cast numeric columns: `pd.to_numeric(col, errors='coerce')`
3. Parse dates: `pd.to_datetime(col, errors='coerce')`
4. Sort by date or primary metric (descending)
5. Drop administrative rows (totals, header duplicates)
6. Remove duplicates — log count dropped

---

## Handoff to EDA

```
DATA HANDOFF:
- DataFrame: [name] ([N] rows × [M] cols)
- Columns: [col] ([type]) ...
- Freshness: [START] to [END]
- Source: [local / SQL / API]
- Known issues: [or "None"]
```

---

## Error Handling

| Scenario | Action |
|----------|--------|
| Source unreachable | Fall back to local files. Note limitation. |
| File missing | Report clearly. Ask user to add file to `[LOCAL_DATA_PATH]`. |
| Required columns missing | Report which. Suggest what data is needed. |
