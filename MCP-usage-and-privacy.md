# MCP usage and privacy

CheckerBoardR's two [stdio tools](MCP-setup-and-LLM-workflow) run the analysis locally. A normal checkout has no analytics destination. On the managed production host, a separate service sends usage counts to the shared ChemGrid Google Analytics property. No additional public MCP endpoint is required.

## What is counted?

| Event | When it occurs |
|---|---|
| `mcp_usage_start` | A request reaches one of the two supported tools. |
| `mcp_usage_complete` | The tool produces a successful analysis and writes its output. |
| `mcp_usage_failed` | The call fails validation, times out, encounters a calculation or file error, or fails for another reason. |
| `mcp_usage_file` | A completed call generates one PNG, SVG, PDF or HTML file. |

A successful HTML report records one start, one completion and one file. Images inside the report do not add events. Opening a saved report offline does not contact GA4. An invalid input counts as one start and one failure. Tool discovery and unknown tool names are ignored.

## What leaves the installation?

The local counter accepts a fixed set of categories for the tool, input type, output format, reference model, comparison panels, plot engine, outcome and traffic source. It also records elapsed processing time. It excludes compound names, dose labels, matrices, result values, output paths, filenames, free text, exception messages and request IDs. The service derives a pseudonymous client ID locally. A launcher can have its own randomly assigned ID. Without one, calls on the same installation share a client estimate.

To opt out on a managed host, set `CHECKERBOARDR_MCP_ANALYTICS=off` in the environment that launches the server and restart that server. Administrators can disable the local relay for the whole host. See [installation and opt-out](https://github.com/jwildenhain/CheckerBoardR.shiny/blob/master/INSTALL.md#optional-production-mcp-analytics).

## Reading the Monday report

Use application `checkerboardr` and interface `mcp` in the shared property. The weekly PDF groups MCP events by application and event name. The Monday review separates regular usage (`usage_source=production`) from live tests (`verification`). The unfiltered PDF can include both. Coverage began on 26 December 2026. Earlier activity cannot be reconstructed from these events.

- **Clients** means total users on start events. Several people can use a shared launcher. Keep website visitors separate.
- **Files** measures generated outputs. Use `output_format=html` for offline reports. Web report clicks use the separate `web_result_download` event.
- **Models** uses `model` for the reference model and `panel_models` for the selected set of comparison panels. A panel set is counted once per file.
- **Timing** uses `duration_ms` on completion and failure events only. Compute a mean separately for each outcome using only events with recorded timing.

Telemetry is best effort. Interruptions or a busy service can leave a start without an outcome. A missing row does not establish zero usage. The regular test suite disables delivery or uses a temporary local socket. Live verification calls carry a separate source label.
