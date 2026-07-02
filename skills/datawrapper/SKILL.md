---
name: datawrapper
description: Use when creating, updating, or publishing any chart or visualization — including when the user says "chart this", "make a chart", "visualize this data", or asks for a column/line/bar chart. Also use when updating or republishing existing Datawrapper charts.
---

# Datawrapper MCP

**REQUIRED COMPANION SKILL:** Always invoke `data-journalism` alongside this skill — it covers chart type selection, data preparation, and visualization best practices.

## Tools

| Tool | Purpose |
|------|---------|
| `mcp__datawrapper__create_chart` | Create a new chart, returns `chart_id` |
| `mcp__datawrapper__upload_data` | Upload CSV string to a chart |
| `mcp__datawrapper__update_metadata` | Set title, description, source, notes, byline |
| `mcp__datawrapper__publish_chart` | Publish and return public URL |
| `mcp__datawrapper__open_chart` | Open chart in browser for manual editing |

## Standard Workflow

1. `create_chart` → get `chart_id`
2. Prepare CSV data (wide format for multi-series)
3. `upload_data` with CSV as a string
4. `update_metadata` — title, description, source, notes (alt text)
5. Set visualization properties via direct API PATCH (see below)
6. `publish_chart` → return public URL to user
7. Optionally `open_chart` for manual tweaks

## Chart Types

- `line-chart` — time series, trends
- `bar-chart` — comparisons, counts by category (renders as column chart when x-axis is years/dates)

## Data Format

**Wide format** for multi-series line charts — one column per series, rows by x-axis value. Empty cells for missing data (Datawrapper handles gaps automatically).

```csv
Year,Series A,Series B,Series C
2000,4.2,,1.1
2001,3.8,2.1,
2002,5.0,3.4,2.2
```

Pass CSV as a raw string to `upload_data` — do not pass a file path.

## Metadata Fields

```
title        — Chart headline
description  — Subheadline / intro text shown above chart
source_name  — Data source label
source_url   — Link on source label
notes        — Maps to the alt text field (see below)
byline       — Author credit
```

## Rules

- **Always write alt text.** Every chart needs a `notes` value describing what the chart shows for screen readers. Write a plain-language sentence or two: what type of chart it is, what the data shows, and the key takeaway. Example: *"A line chart showing season WAR for the top 10 Canadian-born MLB players from 1965 to 2025. Fergie Jenkins dominates the 1960s and 70s, while Joey Votto leads among modern players."*
- **`notes` = alt text.** The `notes` parameter routes to Datawrapper's alt text field, not a visible footnotes area. This is the correct place for accessibility descriptions.
- **No default byline.** Do not set `byline` unless explicitly asked.
- **Legend style: always set to "as legend".** The MCP tool cannot set this, but the Datawrapper API can. After `update_metadata`, PATCH the chart before publishing (see Visualization Properties below).

## Visualization Properties

The MCP tool doesn't expose chart visualization settings, but they can be set via a direct API PATCH. Read the API key from `.datawrapper_api_key.txt`.

```bash
API_KEY=$(cat .datawrapper_api_key.txt)
curl -s -X PATCH "https://api.datawrapper.de/v3/charts/{chart_id}" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"metadata": {"visualize": {"legend": "legend"}}}'
```

**Known properties:**

| Property | Value | Effect |
|----------|-------|--------|
| `legend` | `"legend"` | Show traditional legend box (default: labels next to lines) |

Additional `metadata.visualize` properties can be discovered by GETting the chart after making changes in the editor.

## After Publishing

Always return both URLs to the user:
- **Public URL**: `https://charts.theglobeandmail.com/<id>/1/`
- **Edit URL**: `https://app.datawrapper.de/chart/<id>/edit`

## Common Mistakes

- Passing a file path instead of CSV string to `upload_data`
- Setting `byline` without being asked
- Skipping alt text — every chart needs a `notes` value
- Forgetting to give the user the edit URL alongside the public URL
