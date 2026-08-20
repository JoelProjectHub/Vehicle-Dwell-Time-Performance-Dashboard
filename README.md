# Vehicle Dwell Time Performance Dashboard

<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"> <img src="https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logoColor=white" alt="DAX"> <img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logoColor=white" alt="Power Query"> <img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge&logoColor=white" alt="SQL"> <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">

An interactive Power BI dashboard for monitoring vehicle-processing dwell time across the complete operational lifecycle—from arrival through allocation, completion, release, and shipment.

## Dashboard Preview

<img width="1437" height="982" alt="image" src="https://github.com/user-attachments/assets/4959701f-7365-4623-ba70-bc78dc1236f6" />

## Project Overview

Vehicle-processing operations require visibility into how long units remain at each stage of the operational lifecycle. A high total dwell time may result from delays during allocation, processing, release, or final shipment.

This dashboard separates total vehicle dwell into individual process intervals so that operations teams can identify where delays are occurring and which facilities or vehicle programs are contributing to them.

The report combines executive KPIs, percentile analysis, recent-period comparisons, hold-status controls, vehicle counts, and monthly trends in a single interactive dashboard.

## Vehicle Processing Lifecycle

```mermaid
flowchart LR
    A[Arrival] --> B[Allocation]
    B --> C[Completion]
    C --> D[Release]
    D --> E[Shipment]
```

The dashboard measures both end-to-end dwell time and the time between individual lifecycle milestones.

## Business Questions

The dashboard was designed to answer questions such as:

- How long does it take vehicles to progress from arrival to shipment?
- At which stage are vehicles experiencing the greatest delays?
- Are recent dwell times improving or worsening?
- How does performance vary by facility or vehicle program?
- What is the typical dwell time compared with longer-running cases?
- How many vehicles were included in each calculation?
- How many vehicles experienced a qualifying hold?
- How does performance change when held vehicles are excluded?
- Which process interval is driving overall dwell performance?

## Total Dwell Metrics

The executive section focuses on three end-to-end measures:

| Metric | Description |
| --- | --- |
| **Arrival to Completion** | Days between vehicle arrival and processing completion |
| **Arrival to Release** | Days between vehicle arrival and operational release |
| **Arrival to Shipment** | Days between vehicle arrival and final shipment |

Each KPI includes:

- Average dwell time
- 50th-percentile dwell time
- 80th-percentile dwell time
- Latest 7 days versus the preceding 7 days
- Latest 30 days versus the preceding 30 days
- Previous three weekly results
- Month-to-date performance
- Quarter-to-date performance
- Year-to-date performance
- Total eligible units
- Units with qualifying holds

## Dwell Breakdown Metrics

The dashboard divides the vehicle lifecycle into five operational intervals:

| Metric | Description |
| --- | --- |
| **Arrival to Allocation** | Days between arrival and assignment to an operational process |
| **Allocation to Completion** | Days between allocation and completion of processing |
| **Allocation to Release** | Days between allocation and operational release |
| **Completion to Release** | Days between processing completion and release |
| **Release to Shipment** | Days between release and final shipment |

Analyzing these intervals separately helps identify whether delays occur before processing begins, during processing, after completion, or while awaiting shipment.

## Dashboard Features

- End-to-end vehicle dwell KPIs
- Individual lifecycle-stage metrics
- Average dwell-time calculations
- Median dwell-time analysis
- 80th-percentile analysis
- Seven-day performance comparisons
- Thirty-day performance comparisons
- Weekly, MTD, QTD, and YTD summaries
- Eligible-unit counts for each calculation
- Held-unit counts for each calculation
- All-units and exclude-held-units views
- Dynamic monthly trend selection
- Facility filtering
- Vehicle-program filtering
- Custom date-range selection
- Clear Filters button
- Interactive information tooltips

## Percentile Analysis

Average dwell time can be influenced by a relatively small number of vehicles with unusually long processing times. The dashboard therefore includes two percentile benchmarks:

| Percentile | Interpretation |
| --- | --- |
| **50th Percentile** | Half of eligible vehicles completed the interval within this number of days |
| **80th Percentile** | Eighty percent of eligible vehicles completed the interval within this number of days |

Comparing the average with the 50th and 80th percentiles helps distinguish typical operational performance from the longer-running portion of the vehicle population.

## Hold Analysis

Operational holds can significantly increase vehicle dwell time. The dashboard allows users to switch between:

- **All Units:** Includes every vehicle that meets the selected metric requirements
- **Exclude Held Units:** Removes vehicles with qualifying hold records from the calculation

Each KPI also displays the number of eligible units and the number of those units that experienced a hold.

This allows users to evaluate both total operational performance and performance without hold-related cases.

## Trend Analysis

The monthly trend chart can display any of the primary dwell measures:

- Arrival to Completion
- Arrival to Release
- Arrival to Shipment
- Arrival to Allocation
- Allocation to Completion
- Allocation to Release
- Completion to Release
- Release to Shipment

Users can also switch the trend between all eligible vehicles and vehicles without qualifying holds.

This makes it possible to identify seasonal patterns, operational changes, and recurring process bottlenecks.

## Example DAX Logic

The following simplified measure illustrates the calculation pattern for average arrival-to-shipment dwell:

```DAX
Average Arrival to Shipment =
AVERAGEX(
    FILTER(
        VINInventory,
        NOT ISBLANK(VINInventory[Arrival Date])
            && NOT ISBLANK(VINInventory[Ship Date])
            && VINInventory[Ship Date] >= VINInventory[Arrival Date]
    ),
    DATEDIFF(
        VINInventory[Arrival Date],
        VINInventory[Ship Date],
        DAY
    )
)
```

The production report expands this pattern to support:

- Dynamic date filtering
- Facility and vehicle-program filters
- Held-unit exclusion
- Period-over-period comparisons
- Weekly, MTD, QTD, and YTD calculations
- Median and 80th-percentile measures
- Independent eligible populations for each lifecycle interval

## Calculation Considerations

Each dwell metric is calculated using its own eligible vehicle population.

For example:

- Arrival-to-completion requires valid arrival and completion dates.
- Completion-to-release requires valid completion and release dates.
- Release-to-shipment requires valid release and shipment dates.

Because each interval may contain a different number of eligible records, summary measures should not be assumed to be directly additive.

## Technical Implementation

| Technology | Purpose |
| --- | --- |
| **Power BI Desktop** | Semantic modeling, report development, and dashboard design |
| **DAX** | Dwell calculations, percentile measures, comparisons, and dynamic report logic |
| **Power Query** | Data extraction, cleansing, transformation, and date preparation |
| **SQL** | Lifecycle-date validation, record reconciliation, and source-data analysis |
| **Python** | Supplemental data profiling, validation, and exploratory analysis |
| **Bookmarks and Controls** | Metric switching, hold exclusion, navigation, and filter resets |

## Data Model

The analytical model integrates:

- Vehicle inventory records
- Arrival dates
- Allocation dates
- Processing-completion dates
- Release dates
- Shipment dates
- Vehicle-status history
- Hold records
- Facility dimensions
- Vehicle-program dimensions
- A dedicated calendar table
- Disconnected parameter tables for metric selection

The model is designed so that facility, vehicle program, date range, metric selection, and hold-status selections consistently affect all relevant measures.

## Data Quality and Validation

Validation checks were performed for:

- Missing lifecycle dates
- Duplicate vehicle records
- Invalid placeholder dates
- Shipment dates occurring before arrival
- Completion dates occurring before allocation
- Release dates occurring before completion
- Negative dwell values
- Multiple status records for the same vehicle
- Missing or unmatched hold records
- Inconsistent eligible-unit populations
- Historical count reconciliation
- Filter consistency across related tables

SQL reconciliation queries and Power BI validation measures were used to verify vehicle counts, milestone sequencing, and dwell-time calculations.

## Analytical Workflow

The dashboard supports the following investigation process:

1. **Monitor** total vehicle dwell through the executive KPIs.
2. **Compare** current performance against recent periods.
3. **Review** median and 80th-percentile results.
4. **Identify** the lifecycle stage contributing the most dwell.
5. **Compare** all units with the exclude-held-units population.
6. **Filter** by facility, vehicle program, and reporting period.
7. **Analyze** monthly trends for recurring delays or improvements.

## Skills Demonstrated

- Power BI dashboard development
- Advanced DAX
- Power Query transformation
- SQL data validation
- Python data analysis
- Vehicle lifecycle modeling
- Operational dwell analysis
- Percentile calculations
- Dynamic metric selection
- Period-over-period analysis
- Hold-status analysis
- Interactive report navigation
- Data-quality reconciliation
- Executive dashboard design

## Author

**Joel Perez**

Data Analytics · Business Intelligence · Power BI · Power Platform
**Joel Perez**

Data Analytics · Business Intelligence · Power BI · Power Platform
