# Garment Production Intelligence

### End-to-End Manufacturing Productivity Analytics Using Python, SQL, Statistics and Power BI

An end-to-end data analytics project that explores garment manufacturing productivity, workforce efficiency and operational performance using historical production data.

The project combines data cleaning, exploratory data analysis, statistical analysis, SQL validation and interactive Power BI visualizations to identify productivity trends, departmental differences and potential operational improvement opportunities.

---

## Dashboard Preview

### GARMENT IQ – Manufacturing Intelligence

![GARMENT IQ Executive Overview](powerbi/screenshots/01-executive-overview.png)

**Explore the interactive dashboard:**

- [Download Power BI Dashboard (PBIX)](powerbi/Garment_Production_Intelligence_Final.pbix)
- [Open Editable Power BI Project (PBIP)](powerbi/Garment_Production_Intelligence.pbip)

---

## Project Overview

| Item | Description |
|---|---|
| Project | Garment Production Intelligence |
| Domain | Manufacturing Analytics |
| Dataset | Historical garment production observations |
| Total Records | 1,197 |
| Time Period | January – March 2015 |
| Departments | Sewing and Finishing |
| Team Groups | 24 |
| Main Tools | Python, SQL, Statistics, Power BI |
| Dashboard | GARMENT IQ |

### Project Objectives

- Analyze actual versus targeted production productivity.
- Identify productivity differences between departments.
- Evaluate team-level performance and target achievement.
- Explore overtime, idle time and workforce efficiency.
- Investigate the relationship between operational factors and productivity.
- Develop interactive dashboards to communicate analytical findings.

---

## Technology Stack

| Technology | Application |
|---|---|
| Python | Data cleaning and analytical workflows |
| Pandas | Data manipulation and preparation |
| NumPy | Numerical operations |
| SQL | Data analysis and KPI validation |
| Statistics | Productivity comparisons and statistical analysis |
| Power BI | Interactive dashboard development |
| DAX | Measures, KPIs and analytical calculations |
| Jupyter Notebook | Exploratory and statistical analysis |
| Git & GitHub | Version control and project documentation |

---

## Project Workflow

1. **Data Preparation** – Clean and prepare the garment production dataset using Python.
2. **Exploratory Data Analysis** – Investigate productivity, workforce and operational variables.
3. **Operational Analysis** – Examine overtime, idle time, SMV, style changes and incentives.
4. **Statistical Analysis** – Evaluate departmental productivity differences and relationships.
5. **SQL Analysis** – Generate analytical summaries and validate key metrics.
6. **Power BI Development** – Build interactive reports using DAX measures and visualizations.
7. **Business Interpretation** – Identify important trends, limitations and potential improvement opportunities.

---

## Power BI Dashboard

The GARMENT IQ dashboard contains six interactive report pages.

| Report Page | Main Analytical Focus |
|---|---|
| 01 – Executive Overview | Production KPIs, productivity trends, departments and teams |
| 02 – Performance Analysis | Productivity, overtime, idle time and operational performance |
| 03 – Department Analysis | Sewing and finishing comparisons, targets and SMV |
| 04 – Team Performance | Team rankings, target achievement and workforce productivity |
| 05 – Production Trends | Monthly productivity, target attainment and production records |
| 06 – Operational Insights | Overtime per worker, interruptions, SMV, incentives and style changes |

### Dashboard Screenshots

#### 01. Executive Overview

![Executive Overview](powerbi/screenshots/01-executive-overview.png)

#### 02. Performance Analysis

![Performance Analysis](powerbi/screenshots/02-performance-analysis.png)

#### 03. Department Analysis

![Department Analysis](powerbi/screenshots/03-department-analysis.png)

#### 04. Team Performance

![Team Performance](powerbi/screenshots/04-team-performance.png)

#### 05. Production Trends

![Production Trends](powerbi/screenshots/05-production-trends.png)

#### 06. Operational Insights

![Operational Insights](powerbi/screenshots/06-operational-insights.png)

---

## Key Performance Indicators

The dashboard uses the following overall metrics:

| KPI | Result |
|---|---:|
| Total Production Records | 1,197 |
| Average Actual Productivity | 73.51% |
| Average Target Productivity | 72.96% |
| Productivity Gap | +0.55 percentage points |
| Target Achievement Rate | 73.10% |
| Records Meeting Target | 875 |

### KPI Calculation Logic

**1. Average Actual Productivity**

Average of actual productivity across production records.

**2. Average Target Productivity**

Average of targeted productivity across production records.

**3. Productivity Gap**

Average Actual Productivity minus Average Target Productivity.

**4. Target Achievement Rate**

Percentage of production records where actual productivity meets or exceeds target productivity.

**5. Actual-to-Target Ratio**

Average Actual Productivity divided by Average Target Productivity, multiplied by 100.

---

## KPI Reconciliation

The following results were validated against the project's analytical reports.

| Category | Records | Avg. Actual | Avg. Target | Gap (pp) | Met Target |
|---|---:|---:|---:|---:|---:|
| Overall | 1,197 | 73.51% | 72.96% | +0.55 | 73.10% |
| Sewing | 691 | 72.20% | 72.40% | -0.20 | 82.92% |
| Finishing | 506 | 75.30% | 73.74% | +1.56 | 59.68% |
| January | 542 | 75.54% | 73.35% | +2.19 | 78.04% |
| February | 443 | 71.79% | 72.97% | -1.18 | 66.14% |
| March | 212 | 71.90% | 71.96% | -0.06 | 75.00% |

*Gap values are calculated in percentage points before rounding.*

---

## DAX Measures and Power BI Documentation

The Power BI semantic model includes measures across four analytical areas.

| Area | Measures |
|---|---|
| Counts and Coverage | Total Records, Total Departments, Total Team Groups, Achieved Records, Observed Days |
| Productivity | Average Actual Productivity, Average Target Productivity, Productivity Gap (pp), Target Achievement Rate, Actual-to-Target Ratio |
| Team Analysis | Average Team Productivity, Team Ranking, Top Team Productivity, Top 10 Team Productivity |
| Operational Analysis | Average SMV, Average Overtime, Average Idle Time, Average Workers, Average Style Changes, Overtime per Worker, Median Incentive |

### Technical Files

- [DAX Measure Definitions](powerbi/Garment_Production_Intelligence.SemanticModel/definition/tables/garments_productivity_cleaned.tmdl)
- [DAX Validation Query](powerbi/Validate_Garment_IQ.dax)

The validation query checks key totals, team grouping, ranking and filter contexts.

The Power BI model uses an imported fact table and Power BI's automatic date hierarchy. The Month Start field is used for monthly trend analysis.

---

## Key Business Findings

### 1. Monthly Productivity

- January recorded the highest average actual productivity at 75.54%.
- February had the lowest target achievement rate at 66.14%.
- March contained only 10 observed production days, compared with 26 in January and 23 in February.

### 2. Department Performance

- Finishing recorded an average productivity of 75.30%.
- Sewing recorded an average productivity of 72.20%.
- The observed difference was approximately 3.09 percentage points.
- Statistical analysis using team-clustered confidence intervals indicated uncertainty around this difference.

### 3. Workforce and Overtime

- Estimated overtime per worker averaged 180.14 in finishing.
- Estimated overtime per worker averaged 125.05 in sewing.
- Average SMV differed considerably between the two departments.

### 4. Style Changes and Productivity

Records with zero, one and two style changes had average productivity values of:

| Style Changes | Average Productivity | Records |
|---|---:|---:|
| 0 | 75.04% | 1,050 |
| 1 | 61.50% | 114 |
| 2 | 66.19% | 33 |

### 5. Production Interruptions

In sewing, records with interruptions had an average productivity of 49.18%, compared with 72.82% for records without recorded interruptions.

These are descriptive comparisons and do not establish causation.

---

## Statistical Analysis

The project includes statistical investigations to better understand manufacturing productivity.

Areas explored include:

- Department-level productivity comparisons.
- Team-level productivity variation.
- Pearson correlation analysis.
- Style changes and productivity.
- Incentive and productivity relationships.
- Confidence intervals for departmental productivity differences.

### Supporting Analysis

- [Operational Productivity Analysis](notebooks/03_operational_productivity_analysis.ipynb)
- [Statistical Productivity Analysis](notebooks/04_statistical_productivity_analysis.ipynb)
- [Manufacturing Efficiency Findings](reports/04_manufacturing_efficiency_findings.md)
- [Production Trends Findings](reports/05_production_trends_findings.md)

---

## Project Limitations

- The dataset contains historical observations from January to March 2015.
- The analysis represents garment manufacturing observations from Bangladesh.
- Relationships between operational variables and productivity should not be interpreted as causal effects.
- Repeated team observations and differences in workload may influence comparisons.
- Recorded overtime, incentives and interruptions have limitations that should be considered when interpreting results.
- The dataset covers a limited historical period and may not represent current manufacturing conditions.

---

## How to Explore the Power BI Dashboard

### Option 1 – PBIX File

1. Download `Garment_Production_Intelligence_Final.pbix`.
2. Install and open Power BI Desktop.
3. Open the downloaded PBIX file.
4. Explore the six interactive dashboard pages.
5. Use Date, Department and Team slicers to filter the reports.

### Option 2 – Editable PBIP Project

1. Clone or download this GitHub repository.
2. Keep the PBIP file and its associated Report and SemanticModel folders together.
3. Open `Garment_Production_Intelligence.pbip` using Power BI Desktop.
4. If required, refresh the imported dataset.
5. If the repository has been moved, update the source path through Transform Data and Data Source Settings.
6. Select the local cleaned CSV file from `data/processed/`.

The PBIP project uses PBIR for report definitions and TMDL for the semantic model, providing a source-control-friendly development structure.

---

## Repository Structure

```text
garment-production-intelligence/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 03_operational_productivity_analysis.ipynb
│   └── 04_statistical_productivity_analysis.ipynb
│
├── reports/
│   ├── 04_manufacturing_efficiency_findings.md
│   └── 05_production_trends_findings.md
│
├── powerbi/
│   ├── Garment_Production_Intelligence_Final.pbix
│   ├── Garment_Production_Intelligence.pbip
│   ├── Garment_Production_Intelligence.Report/
│   ├── Garment_Production_Intelligence.SemanticModel/
│   ├── Validate_Garment_IQ.dax
│   └── screenshots/
│
└── README.md
```

*This is a simplified overview of the main project components.*

---

## Author

**Reshmila Erandi**

BSc Physical Science Undergraduate  
University of Kelaniya, Sri Lanka

Interested in Data Analytics, Data Science, Statistical Analysis and Business Intelligence.

- [GitHub](https://github.com/Reshmila2002)
- [LinkedIn](https://linkedin.com/in/reshmilaerandi/)

---

## Project Purpose

This project demonstrates the application of data analytics, statistical techniques, SQL and business intelligence tools to a real-world-style manufacturing productivity analysis.

It was developed as an individual portfolio project to demonstrate practical analytical skills, technical knowledge and the ability to communicate data-driven findings.

---

**Technologies:** Python | SQL | Pandas | NumPy | Statistics | Power BI | DAX | GitHub
