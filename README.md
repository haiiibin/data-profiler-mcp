# data-profiler-mcp

<!-- mcp-name: io.github.haiiibin/data-profiler-mcp -->

[![CI](https://github.com/haiiibin/data-profiler-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/haiiibin/data-profiler-mcp/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/data-profiler-mcp)](https://pypi.org/project/data-profiler-mcp/)
[![PyPI Downloads](https://img.shields.io/pypi/dm/data-profiler-mcp)](https://pypi.org/project/data-profiler-mcp/)
[![Python](https://img.shields.io/pypi/pyversions/data-profiler-mcp)](https://pypi.org/project/data-profiler-mcp/)
[![Glama](https://glama.ai/mcp/servers/haiiibin/data-profiler-mcp/badges/score.svg)](https://glama.ai/mcp/servers/haiiibin/data-profiler-mcp)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.haiiibin%2Fdata--profiler--mcp-6d4aff)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.haiiibin/data-profiler-mcp&version=latest)
[![Listed in awesome-mcp-servers](https://img.shields.io/badge/awesome--mcp--servers-listed-8A2BE2)](https://github.com/punkpeye/awesome-mcp-servers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/haiiibin/data-profiler-mcp/blob/main/LICENSE)

> An [MCP](https://modelcontextprotocol.io) server that lets an LLM understand any tabular data file: point it at a CSV, Parquet, Excel or JSON file and get schema, distributions, data-quality flags and dtype suggestions back as structured JSON.

Stop pasting `df.head()` and `df.info()` into chat. Ask your assistant *"profile `sales.csv`"* and it reads the file itself, then tells you what is in it, what is wrong with it, and how to load it more efficiently.

**[Check your CSV or Excel file in the browser →](https://haiiibin.github.io/tools/csv-health-check/)**

The companion checker runs locally in your tab with no install or file upload. [Try the 21-row sample](https://haiiibin.github.io/tools/csv-health-check/#sample) or [see why a duplicate added C$305 to sales](https://haiiibin.github.io/writing/sales-cleanup/).

Built by [Allen Yu](https://haiiibin.github.io/).

![data-profiler-mcp demo: one prompt returns severity-ranked data-quality flags and a memory-saving dtype plan](https://raw.githubusercontent.com/haiiibin/data-profiler-mcp/main/docs/demo.gif)

Works with **Claude Desktop**, **Claude Code**, **Cursor**, or any MCP-compatible client.

---

## Features

Seven focused tools, all returning clean JSON:

| Tool | What it does |
|---|---|
| `profile_dataset` | One-call overview: shape, memory, missing-value summary, duplicate rows, a per-column summary, and plain-language quality flags. |
| `preview_data` | The first / last / a random sample of `n` rows as real records. |
| `column_stats` | Deep dive on one column: full percentiles, skew/kurtosis, outliers (IQR), a histogram, or top values + string lengths for text. |
| `detect_quality_issues` | A data-quality audit: duplicates, high-missing and constant columns, numbers stored as text, mixed-type columns, whitespace padding, likely IDs, grouped by severity. |
| `suggest_dtypes` | Memory-saving / type-fixing recommendations (text to numeric, low-cardinality to `category`, integer/float downcasting) with estimated savings. |
| `compare_datasets` | Diff two files: added/removed columns, dtype changes, row-count delta, and per-column null-rate and mean side by side. |
| `correlation_matrix` | Correlations between numeric columns (Pearson / Spearman / Kendall): pairs ranked by strength, multicollinearity flags at \|r\| >= 0.9, and target-vs-rest ranking via `column`. |

Supported formats: **CSV, TSV, Parquet, Excel (`.xlsx`/`.xls`), JSON and JSON Lines**. The default profile covers up to 1,000,000 rows. If the file exceeds the cap, the result is flagged as sampled. CSV, TSV and Excel readers request one extra row to detect truncation. Parquet, JSON and JSON Lines files load into memory in full before the row limit is applied.

No dataset at hand? [`examples/sample.csv`](https://github.com/haiiibin/data-profiler-mcp/blob/main/examples/sample.csv) is a small sales export with deliberate quality issues (missing regions, a duplicate row, a constant column, whitespace padding) -- ask your assistant to *"profile examples/sample.csv"* and see what it flags.

---

## Install

No install needed to try it: open the [Glama server page](https://glama.ai/mcp/servers/haiiibin/data-profiler-mcp) and use **Try in Browser** to call the tools against a sandbox (the repo ships `examples/sample.csv` at `/app/examples/sample.csv` to profile).

Requires Python 3.10+.

Requires MCP Python SDK 2.x (`mcp>=2,<3`). SDK 1.x is feature-frozen upstream and no longer supported here; 0.3.0 is the last release that ran on it.

```bash
# with uv (recommended)
uv tool install data-profiler-mcp

# or with pip
pip install data-profiler-mcp
```

Or run it straight from source without installing:

```bash
git clone https://github.com/haiiibin/data-profiler-mcp
cd data-profiler-mcp
uv run data-profiler-mcp
```

---

## Configure your client

### Claude Desktop

Edit `claude_desktop_config.json`
(macOS: `~/Library/Application Support/Claude/`, Windows: `%APPDATA%\Claude\`) and add:

```json
{
  "mcpServers": {
    "data-profiler": {
      "command": "data-profiler-mcp"
    }
  }
}
```

Running from source instead of installing? Point it at the checkout:

```json
{
  "mcpServers": {
    "data-profiler": {
      "command": "uv",
      "args": ["--directory", "/absolute/path/to/data-profiler-mcp", "run", "data-profiler-mcp"]
    }
  }
}
```

Restart Claude Desktop and the tools appear under the plug icon.

### Claude Code

```bash
claude mcp add data-profiler -- data-profiler-mcp
```

---

## Usage

Once connected, just talk to your assistant:

- *"Profile `~/data/sales_2025.csv` and tell me what's in it."*
- *"Are there any data-quality problems in `customers.parquet`?"*
- *"Show me 20 random rows from `events.jsonl`."*
- *"Give me full stats for the `revenue` column, including outliers."*
- *"How can I shrink this DataFrame's memory usage?"*
- *"What changed between `snapshot_jan.csv` and `snapshot_feb.csv`?"*

### Example: `profile_dataset`

Selected fields returned for [`examples/sample.csv`](https://github.com/haiiibin/data-profiler-mcp/blob/main/examples/sample.csv).

```json
{
  "shape": {
    "rows": 21,
    "columns": 8,
    "sampled": false
  },
  "missing_summary": {
    "total_missing_cells": 22,
    "pct_missing": 13.1,
    "columns_with_missing": 2
  },
  "duplicate_rows": {
    "count": 1,
    "pct": 4.76
  },
  "quality_flags": [
    "[warning] 1 duplicate rows (4.8% of the table).",
    "[warning] order_date: Values parse as dates/timestamps but the column is stored as text.",
    "[info] region: 1 values have leading or trailing whitespace.",
    "[high] coupon: 85.7% of values are missing.",
    "[warning] currency: Column holds a single constant value; it carries no information."
  ]
}
```

### Example: `detect_quality_issues`

The same file returns five issues. The file path and shape are omitted below.

```json
{
  "issue_count": 5,
  "severity_counts": {
    "high": 1,
    "warning": 3,
    "info": 1
  },
  "issues": [
    {
      "column": "coupon",
      "issue": "high_missing",
      "severity": "high",
      "detail": "85.7% of values are missing."
    },
    {
      "column": null,
      "issue": "duplicate_rows",
      "severity": "warning",
      "detail": "1 duplicate rows (4.8% of the table)."
    },
    {
      "column": "order_date",
      "issue": "datetime_stored_as_text",
      "severity": "warning",
      "detail": "Values parse as dates/timestamps but the column is stored as text."
    },
    {
      "column": "currency",
      "issue": "constant_column",
      "severity": "warning",
      "detail": "Column holds a single constant value; it carries no information."
    },
    {
      "column": "region",
      "issue": "whitespace_padding",
      "severity": "info",
      "detail": "1 values have leading or trailing whitespace."
    }
  ]
}
```

---

## How it works

The server is built on the MCP Python SDK's [MCPServer](https://github.com/modelcontextprotocol/python-sdk) and reads files with pandas (plus pyarrow for Parquet and openpyxl for Excel). Every tool returns a plain, JSON-serializable dict, with NumPy scalars, `NaN`/`inf` and timestamps normalized so the output is safe to hand straight back to a model. The server reads local files and sends results to your MCP client. Your client settings determine which results are shared with a model provider.

---

## Development

```bash
uv venv
uv pip install -e ".[dev]"
uv run pytest
```

---

## License

MIT. See [LICENSE](https://github.com/haiiibin/data-profiler-mcp/blob/main/LICENSE).
