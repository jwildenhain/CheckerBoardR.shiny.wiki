# News and frequently asked questions

## How should I cite CheckerBoardR?

**If you use CheckerBoardR in your research, please cite the ChemGRID paper.**

Wildenhain J et al. [Systematic chemical-genetic and chemical-chemical interaction datasets for prediction of compound synergism](https://doi.org/10.1038/sdata.2016.95). *Scientific Data* **3**, 160095 (2016).

Select **Copy citation** on the About tab or below the methods paragraph. If you use a published checkerboard, also cite the source study linked from its catalogue entry.

## December 25, 2026 · Scientific corrections

**Recalculate earlier Loewe and Consensus results before reporting them.** Start with the original measurements and the same preprocessing and fitting settings. Save the new CSV alongside the original export. For reproducibility, record the [correction commit 779fcf8](https://github.com/jwildenhain/CheckerBoardR.shiny/commit/779fcf8e6e9e2c53a8d278e4b8e1b7d4c1abdbe9) or the later revision you used. The version badge still reads v2.1.5.

### How much could the Loewe correction change a result?

Consider two identical agents whose inhibition at dose *d* is *d* / (1 + *d*). Each agent alone at dose 1 produces 50% inhibition. Together, the two doses behave like dose 2 of one agent, which produces 66.67% inhibition. The combination is exactly additive by construction.

| At dose 1 of each agent | Earlier solver | Corrected solver |
|---|---:|---:|
| Observed inhibition | 66.67% | 66.67% |
| Loewe reference | 50.00% | ≈66.67% |
| Observed minus reference | +16.67 percentage points | ≈0 percentage points |

The previous solver could substitute the average of the two individual responses when it failed to find a solution. The corrected solver uses a bounded search for the effect that satisfies the [Loewe dose equation](Algorithms-and-references#loewe-additivity). Across the 36 wells of this [synthetic regression test](https://github.com/jwildenhain/CheckerBoardR.shiny/blob/779fcf8/tests/scientific_regression.R), the largest absolute score in the production CSV was 0.000030 on the fractional scale.

### What should I check in an earlier report?

| If you used… | Check or regenerate… |
|---|---|
| Loewe or Consensus | Recalculate both references and scores. Consensus can change wherever Loewe determines the largest expected response. |
| Replicate heatmaps | Regenerate SEM and bootstrap interval labels. Previously, a label could appear on a different dose pair. |
| Z inversion | Regenerate figures and check the signs against the CSV. Inversion now changes only colours or height direction. |
| MCP with CSV, TSV or TAB | Compare the original units with figure axes. Earlier plots could label nM or µg/mL as µM without converting the numeric doses. |
| An isobologram | Confirm that both single agents reached the chosen endpoint. An earlier line could use fitted EC50 values instead. |
| Scientific notation | Check imported doses against the source. For example, `1e-5uM` means 0.00001 µM. Rerun any model that received incorrect doses. |
| A pasted grid | Verify row labels, column labels and dimensions. Earlier imports could treat the first dose column as response data. |
| Copied methods text | Select the intended matrix again and copy the paragraph. Check the metric name and mean against the summary. |

### What does `Loewe_limited` mean?

A value of `TRUE` marks a well where a plateau or response boundary prevented an exact solution. The CSV includes the bounded estimate. Inspect the single-agent curves and flag the limitation in a report. For replicate data this flag is set if any replicate was limited.

### Why is the additivity line missing?

The [isobologram](Plots-and-settings#endpoint-isobologram) requires two measured single-agent doses at the same endpoint. A combination can reach 90% inhibition even when neither agent does so alone. You may see the combination contour without a dashed line or shading. A minimum FICI also requires a qualifying well containing both agents.

## December 1, 2026 · Published checkerboards

The [searchable catalogue](https://checkerboardr.chemgrid.org/catalogue/index.html) contains 396 measured grids from five studies. Each record links its paper, source matrix and editable visualization.

### Can I change a published example?

[Open MK-1775 × Niraparib](https://checkerboardr.chemgrid.org/?example=oneil-mk-1775-niraparib-ocubm-block-1), expand **Edit measurements**, change a value and select **Apply changes**. **Download current CSV** saves your session copy. **Restore published values** returns to the original grid. Your edits stay in your session.

### Why is the catalogue Bliss mean different from the app mean?

The catalogue averages wells containing both drugs and reports percentage points. The app reports the whole-grid mean in fractional units, including the zero-dose axes. To reproduce the catalogue value, export the unedited matrix with baseline correction set to **None**, exclude both single-agent axes, average `Bliss_score` and multiply by 100. The original authors may have used a different interaction model.

[Data import](Data-input-and-preprocessing) · [Plots and settings](Plots-and-settings) · [MCP examples](MCP-setup-and-LLM-workflow)
