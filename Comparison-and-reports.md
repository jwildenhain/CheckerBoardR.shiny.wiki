# Compare models and reproduce a report

[Open rapamycin × tacrolimus in CheckerBoardR](https://checkerboardr.chemgrid.org/?example=cokol-rapamycin-tacrolimus-s-cerevisiae-by4741-dataset-rap-tac-txt) and choose **Compare models**. This example uses the published yeast growth measurements from [Cokol et al. (2011)](https://doi.org/10.1038/msb.2011.71). The [catalogue entry](https://checkerboardr.chemgrid.org/catalogue/cokol-rapamycin-tacrolimus-s-cerevisiae-by4741-dataset-rap-tac-txt.html) gives the source, dose assignments and extraction method.

## Read the comparison

![Three score heatmaps for rapamycin and tacrolimus with outlined disagreements](images/rapamycin-tacrolimus.png)

The shared scale is in percentage points (pp). Positive scores mean greater inhibition than the reference predicts. A negative score means less. Both single-agent axes remain visible in the figure. Only wells containing both drugs contribute to the comparison table.

An outline marks a well where at least one of Bliss, Loewe and HSA is above the positive tolerance and another is below its negative. For example, at ±5 pp, +6 and −7 conflict, while +6 and −3 do not. A value exactly on the boundary counts as neutral. The default tolerance is zero, with a numerical noise floor of 0.00000001 pp. The tolerance changes the flags and counts only. It is a descriptive choice. It does not establish significance.

The **Dose pairs** table puts conflicts first. **Spread** is the highest minus lowest of the three scores at that well. Check the single-agent curves and any [limited Loewe estimates](News-and-FAQ#what-does-loewe_limited-mean) before interpreting a difference.

## Build a figure

Choose two to five score panels in **Figure builder**. Set the title, column count, panel size, palette, optional values and outlines. ZIP and Consensus can join the figure. The comparison table and outlines always use Bliss, Loewe and HSA. Settings for baseline correction and controls are under **Data upload**. Fitting, custom axis labels and X/Y flips are under **Data visualization**.

**Editable SVG** preserves text and vector cells. **Vector PDF** exports the same heatmap layout. The plot omits some ticks or numbers on dense grids. Exact dose labels remain in the CSV.

## Inspect dose effects

Select **Preview 3D surfaces and single-agent effects**. These plots appear in every offline report even when the preview is closed.

![Model scores viewed from the opposite corner](images/rapamycin-tacrolimus-reverse.png)

Use **Front** and **Opposite corner** independently for the two groups of surfaces. Each vertex represents a tested well. Triangle colours average the three corner values. The plots use equal spacing between successive doses, even for a dilution series. The score surfaces share the signed heatmap scale. For free rotation and hover details, choose **3D Surface (Interactive Plotly)** under **Data visualization**.

![Single-agent measurements, fitted responses and dashed endpoint](images/rapamycin-tacrolimus-agents.png)

Agent A varies along columns with B at zero. Agent B varies along rows with A at zero. Circles are measured inhibition after preprocessing. Lines show a four-parameter logistic fit or monotonic interpolation. The dashed line marks the chosen FICI endpoint. Expand **Inhibition at every single-agent dose** to compare the original, adjusted and predicted values. The mean absolute deviation summarizes how far the line is from the points, in pp. For replicates, the points are means with bootstrap limits and the curve uses the mean adjusted response.

![Adjusted inhibition and three reference surfaces on a common percentage scale](images/rapamycin-tacrolimus-responses.png)

The response surfaces use percent inhibition. Compare the observed surface with each reference. ZIP calculates its score from the fitted combination response. The [algorithms page](Algorithms-and-references) explains each reference model.

## Save and replay

1. Select **Offline HTML report**. Open the file in a browser without a connection. Reports contain all measurements, including individual replicates and applied edits. Review the contents before sharing.
2. Save the file as `report.html` in the matching [CheckerBoardR checkout](https://github.com/jwildenhain/CheckerBoardR.shiny). Install the [required R packages](https://github.com/jwildenhain/CheckerBoardR.shiny/blob/master/INSTALL.md) and use the R version recorded in the report.
3. Run the command below from the repository root.

```sh
Rscript --vanilla replay_report.R report.html results.csv figure.svg
```

The script checks the calculation file checksum, reruns the analysis and requires the CSV to match the embedded results. The final argument recreates the heatmap figure and can be omitted or changed to `figure.pdf`. If the check fails, confirm the checkout, R version and original report file before using the results. [Both MCP tools](MCP-setup-and-LLM-workflow) also export these reports.

Please cite [Wildenhain et al. (2016)](https://doi.org/10.1038/sdata.2016.95) for ChemGRID and the original paper for any published measurements.
