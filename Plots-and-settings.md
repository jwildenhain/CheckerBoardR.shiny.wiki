# Plots and visualization settings

The screenshots show an illustrative Bliss matrix. Older screenshots label the inversion control **Flip Z**. The current label is **Invert 3D height or reverse heatmap colours**. Read the signed values against the legend for your chosen orientation.

## Compare models

The [illustrated comparison guide](Comparison-and-reports) covers multi-panel SVG/PDF export, the neutral range, two viewpoints for offline 3D surfaces, single-agent dose tables and report replay. These controls are in **Compare models**. The single-plot engines below are in **Data visualization**.

## 2D contoured heatmap

![CheckerboardR 2D Bliss heatmap and settings](images/plot-2d-heatmap.png)

Each tile is one dose pair. Its colour and text label show the selected matrix value. It is suitable for locating local synergy or antagonism, checking boundaries and exporting a figure for a report.

- **Synergy score** uses observed inhibition minus the model reference for HSA, Bliss, Loewe and Consensus. ZIP uses the fitted combination response minus its reference.
- **Reference effect:** the inhibition predicted under the selected no-interaction model.
- **Observed inhibition:** the normalized or baseline-adjusted experimental response.
- **Replicate uncertainty labels:** none, mean ± SEM or bootstrap 95% CI.
- Changing the orientation reverses the score palette. In the default Nature theme with Synergism selected and inversion off, red indicates a positive score and blue a negative score.

For matched replicates the heatmap looks up uncertainty by both dose labels. The SEM or 95% interval follows the well when you flip either axis, including on rectangular grids. To check a label, match both concentrations in the matrix CSV and compare the corresponding `_sem`, `_ci_lower` and `_ci_upper` columns.

## Endpoint isobologram

Choose **2D Isobologram (MIC / Endpoint Contour)**. The red contour marks the selected inhibition endpoint where the measured grid spans it. A dotted 50% contour can appear as a secondary reference. The diamond marks a minimum-FICI well when available.

The dashed additivity line joins the two lowest tested single-agent doses reaching the selected endpoint. The shaded triangle lies below that line. A well in this triangle must still reach the endpoint to enter the FICI calculation. If either agent fails to reach the endpoint, the plot omits both the line and the shading. An EC50 cannot stand in for a missing 90% endpoint.

Try [MK-1775 × Niraparib](https://checkerboardr.chemgrid.org/?example=oneil-mk-1775-niraparib-ocubm-block-1) at the default 90% endpoint to see the contour without the line.

## Interactive 3D Plotly surface

![CheckerboardR interactive 3D Bliss surface and settings](images/plot-3d-interactive.png)

The interactive surface shows the same matrix as height and colour. Peaks identify positive deviations and valleys identify negative deviations. Hovering reports the dose pair and value. This plot is useful for exploring a response landscape, but the 2D heatmap is usually better for exact comparisons.

The camera controls appear for both 3D engines:

- **Rotation (Azimuth), 0–360°:** rotates around the vertical axis.
- **Elevation (Altitude), −90–90°:** changes the viewing angle above or below the surface.
- **Zoom (Distance), 0.5–3.0:** changes camera distance.

Record these values when reproducing a figure.

### Loading and responsiveness

A spinner and **Loading interactive 3D plot…** message appear while the first surface loads or the surface is recalculated. The first view can take several seconds because the app must calculate the results, download the Plotly browser library and initialize WebGL. After 15 seconds, the message explains that loading is still in progress and suggests switching to the **2D Heatmap** while waiting. If the connection is lost, reload the page when prompted.

Rotation, elevation and zoom update the existing Plotly camera without rebuilding the surface or WebGL canvas. Changing the data, model, publication theme or axis flips still refreshes the surface.

The loading and camera changes were checked locally and on TyersChem2 using automated browser tests, including a deliberately held library download, loading completion, camera reuse and a theme refresh. Mobile and cross-browser appearance have not been manually reviewed. The test command and deployment requirements are documented in the repository's [installation guide](https://github.com/jwildenhain/CheckerBoardR.shiny/blob/master/INSTALL.md).

## Single-agent 4PL curves

![CheckerboardR single-agent fitted curves and settings](images/plot-1d-curves.png)

This view plots the two zero-partner-dose series and their fitted four-parameter logistic curves. Use it before trusting model-dependent scores:

- Confirm that each single-agent series spans a meaningful response range.
- Look for non-monotonicity, sparse points or a poorly constrained midpoint.
- Compare the fitted curve with the observations before relying on IC50, Loewe or ZIP results.
- Clear **Apply 4PL Hill Single-Agent Curve Fitting** to use monotonic interpolation instead of the fitted curves.

This plot does not display combination wells; it diagnoses the marginal curves used by the response-surface calculations.

## Static Base R 3D surface

![CheckerboardR static 3D Bliss surface and selected engine](images/plot-3d-static.png)

The static surface provides a non-interactive 3D fallback and is useful for deterministic vector export. It uses the selected rotation and elevation settings. Because perspective can hide cells, accompany a 3D figure with a 2D heatmap or exported matrix.

## Dose-pair synergy barometer

The barometer appears below the summary table. Select an Agent A concentration and an Agent B concentration to compare the observed inhibition at that well with the HSA, Bliss, Loewe, ZIP and consensus reference effects. The plotted delta is:

```text
delta = observed inhibition - reference inhibition
```

A positive delta indicates more inhibition than predicted by that model; a negative delta indicates less. The accompanying table shows reference, observed and delta values to six decimal places. This is the clearest way to explain why two models disagree at a particular dose pair.

## Settings shared by the plots

### Synergy model

Choose Bliss, HSA, Loewe, ZIP, conservative consensus or raw input data. See [Algorithms and scientific references](Algorithms-and-references) for the null hypothesis behind each choice.

### Matrix to visualize

| Choice | Displayed quantity |
|---|---|
| Synergy score | Observed minus reference, or fitted minus reference for ZIP |
| Reference effect | Expected inhibition if the selected null model holds |
| Observed inhibition | Experimental inhibition after normalization and optional baseline correction |

ZIP additionally calculates a fitted combination-response surface, which is included in the matrix export.

### 4PL fitting

When enabled, four-parameter logistic curves provide continuous single-agent predictions and inverse dose estimates. When a stable fit is unavailable, CheckerboardR falls back to monotonic linear interpolation. The raw observations are not overwritten.

### Axis controls

- **Flip X:** reverses the Agent A display order.
- **Flip Y:** reverses the Agent B display order.
- **Invert 3D height or reverse heatmap colours** reverses the height axis in 3D and the colour scale in 2D. A score of −0.038 keeps its minus sign in either view.

These are display transformations. They do not alter the uploaded measurements or exported underlying matrices.

### Publication themes

| Theme | Intended appearance |
|---|---|
| Nature | Classic grey/Arial |
| Science | High-contrast white/Helvetica |
| The Economist | Light blue/Trebuchet MS |
| Financial Times | Warm salmon/Georgia |

### Copying methods and exporting results

**Copy Methods Text** describes the matrix selected under **Matrix to visualize**. For example, **Bliss Reference Effect** summarizes the expected response. Select **Synergy score** to summarize the interaction instead. The mean includes the single-agent axes and uses fractional units. See the [catalogue comparison](News-and-FAQ) for the percentage-point convention.

Use **Export Score & Reference Matrices** for per-well results. Inspect `Loewe_limited` before interpreting Loewe or Consensus. For ZIP, the score uses the fitted combination response minus its reference.

### Labels and export size

Enable **Customize Labels & Title** to set the Agent A axis, Agent B axis and plot title. Enable **Adjust Export Dimensions** to set output width and height (minimum 200 px). PDF, SVG and EPS are preferred for publication; use PNG for slides or web documentation.

