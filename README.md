# AeroScope — Beyond the Delay

**Flight Performance Intelligence | 2015 U.S. domestic flights**

DEPI · Data Analysis Track · Round 5 · Final Project

[![Explore AeroScope](https://img.shields.io/badge/Explore-Live%20Experience-1676b8?style=for-the-badge)](https://aeroscope-experience.vercel.app)
[![Power BI](https://img.shields.io/badge/Open-Power%20BI%20Report-F2C811?style=for-the-badge)](Power_BI/AeroScope.pbix)
[![Gallery](https://img.shields.io/badge/View-Report%20Gallery-16334c?style=for-the-badge)](Power_BI/README.md)

![AeroScope Power BI home page — dark mode](Power_BI/Screenshots/Dark/00_Home_Page.webp)

> What can 5.8 million scheduled flights tell us about punctuality, disruption, and the performance of an aviation network?

AeroScope is an end-to-end descriptive and diagnostic data analytics project. Our team explored a full year of U.S. domestic flight records, resolved data quality problems, established consistent analytical definitions, and translated the results into an interactive Power BI report and an immersive web experience.

## Start here

| If you want to… | Go to |
|---|---|
| Experience the project story, findings and team | [AeroScope Experience — live website](https://aeroscope-experience.vercel.app) |
| Explore the actual Power BI report | [AeroScope.pbix](Power_BI/AeroScope.pbix) |
| Preview every report page, no Power BI required | [Light & dark report gallery](Power_BI/README.md) |
| See how the data was understood and prepared | [Python notebooks and reports](Python/README.md) |
| Inspect the analytical queries and their reference outputs | [SQL Server analysis](SQL/README.md) |
| Read the original project documentation | [Project documentation (PDF)](Documentation/Project_Documentation.pdf) |
| Explore the 3D website implementation | [AeroScope-Experience repository](https://github.com/jo-dawoud/AeroScope-Experience) |

## 01 · The scale of the problem

| Scheduled flight records | Airlines | Airports | Directional routes |
| ---: | ---: | ---: | ---: |
| **5,819,079** | **14** | **322** | **4,698** |

The original dataset consists of `flights.csv` (31 source columns), `airlines.csv` and `airports.csv`. It covers January–December 2015 and includes schedules, airport identifiers, airline codes, operational timestamps, distance, flight outcomes and reported disruption reasons.

We started with four groups of business questions:

- **Who and where?** How do airlines and airports compare on punctuality?
- **When?** How do delays vary with the month, weekday and scheduled departure time?
- **Which routes?** Where does the network experience weak performance, and how often are flights cancelled?
- **Why?** Which reported reasons account for cancellations and the greatest number of delay minutes?

The Power BI report is the full exploratory interface. The web showcase highlights selected results for which we have documented evidence; it does not invent missing aggregates.

## 02 · From raw data to reliable analysis

```mermaid
flowchart LR
    A["Raw CSVs"] --> B["Python: understand and audit"]
    B --> C["Clean and engineer features"]
    C --> D["Analysis-ready export"]
    D --> E["SQL Server: validate and query"]
    E --> F["Power BI: model, DAX and report"]
    F --> G["AeroScope Experience: tell the story"]
```

### Python — October changed the codes

The biggest integration issue was not a missing row or an incorrect chart. In October 2015, the airport identifier format changed from alphabetic IATA codes to numeric IDs.

| Data quality issue | Our approach |
|---|---|
| **486,165** October records with unmatched airport identifiers | Standardized numeric IDs using a candidate airport mapping, preserved original identifiers and checked reference matches |
| **105,071** missing arrival delay values | Recognized that these belonged to cancelled or diverted flights; kept structural nulls |
| Negative delays | Kept valid early arrivals and departures |
| 33 records with delays exceeding 24 hours | Flagged extreme observations rather than automatically deleting them |
| Two rows sharing a potential duplicate key | Retained both because their destinations differ |
| Clock values in HHMM format | Standardized time fields and derived scheduled time-of-day groups |

**5,819,079 rows retained → zero unmatched airport or airline records in the saved validation report.** One airport-ID mapping remains provisional (28 flagged rows); a reference match is not proof of historical identity. Three airport references lack valid coordinates, which affects map coverage but does not remove the flight records.

We engineered flight status, calendar fields, directional routes, cleaned time values and separate eligibility flags for arrival and departure KPIs.

**Inspect the work:** [Data quality audit](Python/Reports/data_quality_report.md) · [Cleaning notebook](Python/Notebooks/04_data_cleaning_feature_engineering.ipynb) · [EDA with saved visualizations](Python/Notebooks/05_exploratory_data_analysis.ipynb) · [Validation report](Python/Reports/validation_report.json) · [Data dictionary](Python/Reference/data_dictionary.csv)

### SQL — one definition for every KPI

We prepared the analysis-ready data for SQL Server and documented the business rules behind the report. The analytical layer includes queries for overall performance, airlines, monthly trends, departure performance, delay reasons and cancellation reasons.

An arrival is classified as delayed if its arrival delay is **15 minutes or more**. Cancelled and diverted flights are excluded from the completed-flight arrival delay denominator; cancellation and diversion rates use all scheduled flight records.

```sql
COUNT_BIG(CASE WHEN ARRIVAL_KPI_ELIGIBLE = 1 THEN 1 END) AS [Eligible Flights],
COUNT_BIG(CASE WHEN ARRIVAL_KPI_ELIGIBLE = 1
               AND ARRIVAL_DELAY >= 15 THEN 1 END) AS [Delayed Flights]
```

The repository includes SQL reference results and a saved Power BI validation snapshot, allowing the same KPI definitions to be compared across tools.

[SQL analysis](SQL/Analysis) · [KPI definitions](SQL/KPI_Definitions.md) · [SQL results](SQL/Results) · [Power BI validation](SQL/Results/powerbi_validation.tsv)

## 03 · What the data revealed

| Measure | Recorded result |
|---|---:|
| Completed flights eligible for arrival KPIs | 5,714,008 |
| On-time arrivals (under 15 minutes late) | **81.39%** |
| Delayed arrivals (15 minutes or more) | **18.61%** |
| Cancelled flights | 89,884 (1.54% of scheduled flights) |
| Diverted flights | 15,187 (0.26% of scheduled flights) |
| Average signed arrival delay | 4.41 minutes |
| Average arrival delay among late arrivals | 58.91 minutes |
| Arrival delays of 60+ minutes | 325,591 |
| Arrival delays of 120+ minutes | 116,256 (subset of 60+) |

![Executive overview](Power_BI/Screenshots/Dark/01_Executive_Overview.png)

### Seasonality matters more than volume alone

June had the highest arrival delay rate (**23.48%**) and October had the lowest (**12.44%**). July had the largest scheduled flight volume (520,718 flights), but not the highest delay rate.

![Time trends](Power_BI/Screenshots/Light/03_Time_Trends.png)

### Airlines have different punctuality patterns

Hawaiian Airlines recorded an 88.67% on-time arrival rate, compared with 70.29% for Spirit Air Lines in the historical dataset. Spirit also had the highest signed average arrival delay (14.47 minutes). Differences in routes, schedules and operating conditions matter; this is a descriptive comparison, not a causal evaluation.

![Airline performance](Power_BI/Screenshots/Dark/02_Airline_Performance.png)

### A cancellation is not the same as a delay

Weather represents **48,851 of 89,884 cancellations (54.35%)**. Late-arriving aircraft account for **24,961,931 reported delay minutes**, the largest category, followed by airline and air-system reasons. A single delayed flight may have multiple reported causes.

![Delay and cancellation reasons](Power_BI/Screenshots/Dark/06_Delay_Cancellation.png)

These findings suggest areas for further investigation: seasonal staffing and scheduling, weather contingency planning, turnaround buffers and delay propagation. They describe 2015 operations, not current airline performance.

[Overall results](SQL/Results/overall_sql_results.tsv) · [Monthly results](SQL/Results/monthly_sql_results.tsv) · [Airline results](SQL/Results/airline_sql_results.tsv) · [Cancellation reasons](SQL/Results/cancellation_reason_sql_results.tsv) · [Delay reasons](SQL/Results/delay_reason_sql_results.tsv)

## 04 · Power BI — explore the network

The report connects the findings to eight navigation and analytical views, with both light and dark presentations, including the new home page. The saved measure reference documents 44 DAX measures.

| Report view | What you can explore |
|---|---|
| Home | Enter the report, switch theme or explore the project website |
| Executive Overview | Flight scale, status, punctuality and headline KPIs |
| Airline Performance | Compare carrier performance and flight volumes |
| Time Trends | Examine how performance varies over time |
| Airports & Geography | Investigate origin and destination airports and states |
| Routes & Network | Explore directional flight routes |
| Delay & Cancellation Reasons | Compare reported reasons and minutes |
| Insights & Methodology | Review findings and analytical definitions |

| Airports & Geography | Routes & Network |
|---|---|
| ![Airports and Geography](Power_BI/Screenshots/Light/04_Airports_Geography.png) | ![Routes and Network](Power_BI/Screenshots/Dark/05_Routes_Network.png) |

[**Open the full light/dark gallery →**](Power_BI/README.md) · [Download the PBIX](Power_BI/AeroScope.pbix) · [DAX reference](Power_BI/DAX_Measures.md)

## 05 · Experience the project

AeroScope Experience turns the analytics into a continuous 3D flight: business questions, the October airport-code anomaly, Python cleaning, SQL KPI definitions, selected visual findings and the people behind the project. It includes scene navigation, evidence links, and an arrival QR linking back to this repository.

The website is a storytelling companion, not a live database or an embedded Power BI report.

[**Launch AeroScope Experience →**](https://aeroscope-experience.vercel.app) · [Website source](https://github.com/jo-dawoud/AeroScope-Experience)

## 06 · The team

Six contributors collaborated across data preparation, SQL, visualization, documentation and delivery.

| Team member | Roles |
|---|---|
| **Youssef Abdelrahman** | Project Leader & Project Manager · SQL Contributor · Documentation & Presentation Lead |
| **Ahmed Farag** | Python Stage Leader |
| **Abdelaziz Keshk** | SQL Stage Leader |
| **Youssef Ghoniem** | Power BI Stage Leader |
| **Khaled Kenawy** | Power BI Contributor |
| **Ahmed Hany** | Documentation & Presentation Contributor |

[Meet the flight crew on the live experience](https://aeroscope-experience.vercel.app) · [Team assignments](https://github.com/jo-dawoud/AeroScope-Experience/blob/main/data/team.json)

## Reproduce or explore the analysis

1. **Browse:** the [report gallery](Power_BI/README.md) and [live experience](https://aeroscope-experience.vercel.app) require no local setup.
2. **View the report:** download [AeroScope.pbix](Power_BI/AeroScope.pbix) and open it in a compatible Power BI Desktop version. Refresh may require the original data source and credentials.
3. **Get the dataset:** [U.S. DOT/BTS flight dataset on Kaggle](https://www.kaggle.com/datasets/usdot/flight-delays/data) or the [project raw and processed data archive](https://drive.google.com/file/d/1nFd6_Jun76yDDsNjjq8ahTQboqmt0P1p/view).
4. **Prepare data:** use the [Python setup and notebook order](Python/README.md). The original airport-ID mapping CSV is an external prerequisite.
5. **Inspect SQL:** follow [SQL prerequisites and execution](SQL/README.md). The SQL package is an analytical layer, not a full database installer.

### Repository map

```text
Data/            Dataset sources and access
Python/          Notebooks, reports and reference data
SQL/             Schema inspection, validation, analysis and results
Power_BI/        PBIX, measures, theme and screenshot gallery
Documentation/   Original project documentation
```

### Evidence, availability and limitations

The figures above come from the project's saved validation files and analytical outputs, not a new execution. The full data archive, external airport mapping, live database refresh and final PBIX runtime have not been independently reverified as part of this documentation update. The original data and its reuse terms remain subject to the dataset provider; third-party assets retain their respective rights. The project presentation is not bundled here.

---

**AeroScope · DEPI Final Project · Flight Performance Intelligence**
