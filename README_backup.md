# garment-production-intelligence
End-to-end garment manufacturing productivity analytics using Python, SQL, Statistics, and Power BI.

## GARMENT IQ Power BI dashboard

[Open the final PBIX](powerbi/Garment_Production_Intelligence_Final.pbix) in Power BI Desktop to explore 1,197 historical garment production observations from January–March 2015. The report includes imported data for offline viewing. The [editable Power BI project](powerbi/Garment_Production_Intelligence.pbip) uses PBIR for the report and TMDL for the semantic model.

![GARMENT IQ Executive Overview](powerbi/screenshots/01-executive-overview.png)

| Report page | What it covers |
|---|---|
| [Executive Overview](powerbi/screenshots/01-executive-overview.png) | Production volume, actual and target productivity, daily trends, departments and teams |
| [Performance Analysis](powerbi/screenshots/02-performance-analysis.png) | Observation-level SMV and overtime plots, idle time and team productivity |
| [Department Analysis](powerbi/screenshots/03-department-analysis.png) | Sewing and finishing volumes, targets, SMV, idle time and summary |
| [Team Performance](powerbi/screenshots/04-team-performance.png) | Top 10 groups, target comparison, workforce scatter and dynamic ranking |
| [Production Trends](powerbi/screenshots/05-production-trends.png) | Monthly productivity, target attainment, record counts and days observed |
| [Operational Insights](powerbi/screenshots/06-operational-insights.png) | Estimated overtime per worker, interruptions, SMV, style changes, incentives and recommendations |

Use **Ctrl+click** on the sidebar navigator in Desktop edit mode or select a report tab. Each page has its own Date, Department and Team slicers. Hover over a slicer header and select the eraser to clear it. Scroll within dense team visuals and the interruptions table to see remaining entries or columns.

To refresh after moving the repository, open **Transform data → Data source settings → Change Source** and select the local [cleaned CSV](data/processed/garments_productivity_cleaned.csv). If Power BI displays an empty editable project on first open, refresh it after setting the source. Keep the `.pbip`, `.Report` and `.SemanticModel` items together when moving the project.

### KPI reconciliation

| Slice | Records | Avg. actual | Avg. target | Gap (pp) | Met target |
|---|---:|---:|---:|---:|---:|
| Overall | 1,197 | 73.51% | 72.96% | +0.55 | 73.10% |
| Sewing | 691 | 72.20% | 72.40% | −0.20 | 82.92% |
| Finishing | 506 | 75.30% | 73.74% | +1.56 | 59.68% |
| January | 542 | 75.54% | 73.35% | +2.19 | 78.04% |
| February | 443 | 71.79% | 72.97% | −1.18 | 66.14% |
| March | 212 | 71.90% | 71.96% | −0.06 | 75.00% |

The 24 teams use department plus team number as the group identifier. Average team productivity weights the 24 group means equally (73.63%). The overall average weights each observation equally (73.51%). The actual-to-target ratio divides the average actual by the average target (100.75%). The target achievement rate counts records where actual meets or exceeds target (875 of 1,197, or 73.10%). Percentage-point gaps are calculated before rounding.

The [DAX definitions](powerbi/Garment_Production_Intelligence.SemanticModel/definition/tables/garments_productivity_cleaned.tmdl) include the following measures. The [validation query](powerbi/Validate_Garment_IQ.dax) checks key totals, grouping, ranking and filter contexts in Power BI Desktop's DAX Query View.

| Area | Measures |
|---|---|
| Counts and coverage | Total Records, Total Departments, Total Team Groups, Achieved Records, Observed Days |
| Productivity | Average Actual Productivity, Average Target Productivity, Productivity Gap (pp), Target Achievement Rate, Actual-to-Target Ratio |
| Teams | Average Team Productivity, Team Ranking, Top Team Productivity, Top 10 Team Productivity |
| Operations | Average SMV, Average Overtime, Average Idle Time, Average Workers, Average Style Changes, Overtime per Worker, Median Incentive |

The model uses one imported fact table and Power BI's automatic date hierarchy. Month Start is a date formatted as month and year. Date, department and team uniquely identify the 1,197 source observations. Scatter points can overlap when observations share the same coordinates. The two existing department-specific measures are retained for compatibility. The original report's team-identifier measure and stale rank calculations were replaced by the existing row-level Team Label and a filter-aware ranking measure.

### Findings and limitations

- February had the lowest target attainment, at 66.14%. March has 10 observed days, versus 26 in January and 23 in February. The dashboard's monthly KPIs reconcile to the [SQL trends report](reports/05_production_trends_findings.md).
- Sewing averaged 49.18% on 18 records with interruptions and 72.82% on 673 records without recorded interruptions. Finishing had no recorded interruptions. Compare sewing cases with similar production conditions before changing processes. The decimal idle-time import preserves six fractional values and reproduces the [SQL manufacturing report](reports/04_manufacturing_efficiency_findings.md)'s rounded sewing mean of 1.26.
- Estimated overtime per worker averaged 180.14 in finishing and 125.05 in sewing. The estimate averages each record's overtime divided by workforce size. The SQL manufacturing report compares quartiles of the same row-level estimate within sewing. Average SMV was 3.89 in finishing and 23.25 in sewing. Compare Overtime and SMV within departments given their different work and staffing patterns.
- Records with zero, one and two style changes averaged 75.04%, 61.50% and 66.19%, respectively, across 1,050, 114 and 33 records. The incentive table keeps all observations and reports counts and medians for three descriptive BDT bands. The [Python operational analysis](notebooks/03_operational_productivity_analysis.ipynb) reports Pearson correlation of 0.0765 across all records and 0.3091 after restricting the sample to incentives at or below 119 BDT. The 3,600 BDT maximum warrants review with the other unusually high payments.
- Finishing's observed mean was 3.09 percentage points higher than sewing's. The [statistical notebook](notebooks/04_statistical_productivity_analysis.ipynb) reports a team-clustered 95% interval that includes zero. The dashboard shows historical observations from Bangladesh. Workload, repeated team observations and payment timing limit interpretation of these associations.
