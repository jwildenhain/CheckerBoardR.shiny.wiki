# CheckerboardR

CheckerboardR is a browser-based R Shiny application for analysing two-agent checkerboard experiments. It accepts viability/OD or normalized inhibition matrices, calculates endpoint-based FICI and response-surface interaction scores, and produces publication-ready plots.

**Live application:** <https://checkerboardr.chemgrid.org/>  
**Source:** <https://github.com/jwildenhain/CheckerBoardR.shiny>

## Citing CheckerBoardR

**If you use CheckerBoardR in your research, please cite the ChemGRID paper.**

Wildenhain J et al. [Systematic chemical-genetic and chemical-chemical interaction datasets for prediction of compound synergism](https://doi.org/10.1038/sdata.2016.95). *Scientific Data* **3**, 160095 (2016).

Select **Copy citation** on the About tab or below the methods paragraph. If you use a published checkerboard, also cite the source study linked from its catalogue entry.

## Version 2.2.0 · Compare models and build reports

[Try the illustrated walkthrough](Comparison-and-reports). Compare three models at each dose pair, export a shared-scale SVG or PDF and save a self-contained HTML report. Explore the 3D surfaces and single-agent effects offline or create the same report with [MCP](MCP-setup-and-LLM-workflow).

## December 25, 2026 · Calculation update

**Recalculate earlier Loewe and Consensus results before reporting them.** The [correction notice and FAQ](News-and-FAQ) explain which figures to regenerate, how to read `Loewe_limited` and why the old solver could report synergy for an additive pair.

[Browse 422 published checkerboards](https://checkerboardr.chemgrid.org/catalogue/index.html) or [open an editable example](https://checkerboardr.chemgrid.org/?example=oneil-mk-1775-niraparib-ocubm-block-1). Edits affect your session copy.

## Start here

1. Read [Preparing and loading data](Data-input-and-preprocessing).
2. Choose a method using [Algorithms and scientific references](Algorithms-and-references).
3. Configure the display using [Plots and visualization settings](Plots-and-settings).
4. For programmatic analysis, follow [MCP setup and LLM workflow](MCP-setup-and-LLM-workflow).

## What CheckerboardR reports

- Minimum fractional inhibitory concentration index (FICI/ΣFIC) at a selectable inhibition endpoint.
- HSA, Bliss, Loewe, ZIP and conservative consensus reference and score matrices.
- Observed, fitted and expected response matrices.
- Single-agent 4-parameter logistic fits, IC50 estimates and Hill slopes.
- Replicate SD, SEM and bootstrap 95% confidence intervals when matched replicates are uploaded.
- A dose-pair barometer comparing the selected well against every response-surface model.
- PDF, SVG and EPS figures plus an auditable CSV containing scores, reference effects, FICI and uncertainty statistics.

## Important interpretation note

The methods use different definitions of *no interaction*. A positive Bliss score and a positive Loewe score need not agree because they answer different biological questions. Inspect the raw data, single-agent curves, uncertainty and more than one reference model before drawing a biological conclusion. CheckerboardR is an analysis aid, not a substitute for replication, experimental controls or domain-specific validation.

