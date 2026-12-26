# MCP setup and LLM workflow

The local Python server `checkerboardr_mcp_server.py` exposes two tools. Both run the R calculation engine, write local PNG, SVG, PDF or HTML files and return summary statistics, including minimum FICI and the number of wells limited by a Loewe response boundary.

| Starting material | Tool | Required arguments |
|---|---|---|
| CSV, TSV or TAB file | `calculate_synergy_from_csv` | `input_path`, `output_path` |
| Structured JSON or XML | `calculate_synergy_mcp` | `data_format`, `data_content`, `output_path` |

Use absolute paths on the machine running the server. The server processes the matrix locally. Keep `mcp_usage.py` beside the server script even when analytics is disabled. See [MCP usage and privacy](MCP-usage-and-privacy) for production coverage and opt-out settings.

## Requirements

- Python 3
- R and `Rscript`
- The [R packages used by CheckerBoardR](https://github.com/jwildenhain/CheckerBoardR.shiny/blob/master/INSTALL.md), including svglite and htmltools
- A local clone of the repository
- An MCP-capable LLM client with permission to read the data file and write the requested output path

## MCP client configuration

Use the absolute path to your clone. A generic MCP configuration is:

```json
{
  "mcpServers": {
    "checkerboardr": {
      "command": "python3",
      "args": [
        "/absolute/path/to/CheckerBoardR.shiny/checkerboardr_mcp_server.py"
      ]
    }
  }
}
```

Restart the LLM client after changing its MCP configuration. Confirm that both tools appear under `checkerboardr`.

## Supported tool settings

For a file, pass settings directly in `arguments`. For JSON, put them in the payload’s `settings` object.

| Field | Values |
|---|---|
| `synergy_model` | `Data`, `HSA`, `Bliss`, `Loewe`, `ZIP`, `Consensus` |
| `plot_engine` | `2d_ggplot`, `1d_curves`, `2d_isobologram`, `3d_base`, `comparison` |
| `theme_preset` | `Nature`, `Science`, `The Economist`, `Financial Times` |
| `orientation` | `synergism`, `antagonism` |

Use `3d_base` for a 3D PNG and the web app for interactive Plotly. For the CSV and JSON tools, `fici_endpoint` is a fraction in (0, 1]. For example, `0.9` corresponds to 90% in Shiny.

## Export a comparison or report

Both stdio tools accept a top-level `figure` object. Supply an absolute `.html` output path for the [offline report](Comparison-and-reports), `.svg` or `.pdf` for multi-panel heatmaps, or `.png` for a plot. Supplying `figure` or selecting the comparison engine enables a multi-panel PNG.

Example arguments for `calculate_synergy_from_csv` follow.

```json
{
  "input_path": "/absolute/path/antagonism.csv",
  "output_path": "/absolute/path/analysis.html",
  "figure": {
    "models": ["Bliss", "Loewe", "HSA", "ZIP"],
    "columns": 2, "panel_size": 4, "palette": "blue-red",
    "numbers": true, "highlight": true, "tolerance_pp": 1
  }
}
```

For `calculate_synergy_mcp`, supply `figure` alongside `data_format`, `data_content` and `output_path`. The structured response includes `comparison.summary_pp` and, for comparison exports, `comparison.wells_pp`. The viability control defaults to the zero-dose intersection. Set one-based `control_row` and `control_col` in CSV arguments or JSON settings if needed. Use `inhibition_percent` to declare percentages explicitly.

The Python bridge passes validated JSON to a fixed R script on standard input. Run the server with a trusted client and only the file access needed for your analysis. The Shiny URL serves the browser app. Register the Python stdio server with your MCP client.

## Run a CSV from an LLM console

Use the [matrix layout](Data-input-and-preprocessing#matrix-layout) with Agent A across the top and Agent B down the left. The CSV importer reads scientific notation and preserves each axis unit independently. For example, the columns can use nM and the rows µg/mL. If one axis mixes units, first convert all doses on that axis to a single unit. A completely unlabelled unit stays blank. Always check the input scale, since the default data type is `viability`.

```json
{
  "name": "calculate_synergy_from_csv",
  "arguments": {
    "input_path": "/absolute/path/to/my_checkerboard.csv",
    "output_path": "/absolute/path/to/results/bliss.png",
    "data_type": "inhibition",
    "synergy_model": "Bliss",
    "plot_engine": "2d_ggplot",
    "fici_endpoint": 0.9
  }
}
```

Example request for a client with access to the file

```text
Use calculate_synergy_from_csv on /absolute/path/to/my_checkerboard.csv.
Values are fractional inhibition. Preserve the dose labels. Plot the Bliss
score as a heatmap and save it to /absolute/path/to/results/bliss.png.
Report the grid mean and minimum FICI at 90% inhibition.
```

## Structured JSON example

The following payload uses the same measurements as the data guide.

```json
{
  "drug_a": "Illustrative Agent A",
  "drug_b": "Illustrative Agent B",
  "concentrations_a": [0, 1, 2, 4],
  "concentrations_b": [0, 2, 4, 8],
  "data_type": "inhibition",
  "matrix": [
    [0.00, 0.20, 0.60, 0.95],
    [0.10, 0.90, 0.65, 0.92],
    [0.50, 0.90, 0.94, 0.97],
    [0.95, 0.96, 0.98, 0.99]
  ],
  "settings": {
    "synergy_model": "Bliss",
    "plot_engine": "2d_ggplot",
    "theme_preset": "Nature",
    "orientation": "synergism"
  }
}
```

The LLM passes the serialized JSON as `data_content`, sets `data_format` to `json`, and supplies an absolute `.png` `output_path`.

## Direct tool-call shape

MCP clients normally construct this call automatically:

```json
{
  "name": "calculate_synergy_mcp",
  "arguments": {
    "data_format": "json",
    "data_content": "{...serialized payload...}",
    "output_path": "/absolute/path/to/results/checkerboard.png"
  }
}
```

## Validate the MCP server

From the repository root:

```bash
python3 tests/mcp_integration_test.py
python3 tests/mcp_units_test.py
python3 tests/mcp_comparison_test.py
```

The tests cover both tools, PNG, SVG, PDF and report exports, FICI, report replay, validation, unit handling in 396 dose-mapped matrices and rejection of 26 unmapped grids.

## Troubleshooting

- **Tool not discovered:** restart the LLM client and confirm the server path is absolute.
- **`Rscript` not found:** install R or expose `Rscript` on the MCP server process PATH.
- **Unsupported setting:** use the exact case-sensitive values in the table above.
- **Matrix dimensions error:** the row count must equal `concentrations_b`; every row length must equal `concentrations_a`.
- **No FICI:** both single agents must reach the configured endpoint within the tested range.
- **Output path error:** use an absolute path ending in `.png`, `.svg`, `.pdf` or `.html` and ensure its parent is writable.
- **CSV values appear transposed:** columns are Agent A and rows are Agent B; check the header and first column before running the file tool.

