# High Cloud Airlines --- Airline Analytics

## &#x20;Project Overview

**High Cloud Airlines** is an end-to-end airline analytics project
focused on flight operations, passenger demand, capacity utilization,
carrier performance, routes, geography, and time-based trends.

The project uses **SQL, Power BI, Tableau, and CSV datasets** to
transform raw airline data into interactive, business-focused insights.

### Business Objectives

* Analyze flight and passenger trends over time
* Measure capacity utilization and load factor
* Compare airline/carrier performance
* Identify important origin, destination, and market activity
* Analyze weekday, monthly, quarterly, and yearly patterns
* Understand distance, freight, and mail activity
* Support data-driven operational and strategic decisions

\---

## &#x20;Data \& Project Assets

### Primary Data

* **Main Data CSV** --- core airline flight/operation records

### Supporting CSV Files

The project includes nine reference/lookup files covering:

* Aircraft Group
* Aircraft Type
* Carrier Group
* Carrier Operating Region
* Destination Market
* Distance Interval
* Flight Type
* Airline / Carrier
* Origin Markets

These files provide additional business context for the IDs, codes,
carriers, aircraft, markets, and regions in the main dataset.

## &#x20;Key KPIs

KPI                       Purpose

\---

**Total Flights**         Measures overall flight activity
**Total Passengers**      Measures passenger demand
**Available Seats**       Measures offered passenger capacity
**Load Factor**           Measures seat utilization
**Total Distance**        Measures distance operated
**Freight**               Measures cargo activity
**Mail**                  Measures mail transportation
**Airlines / Carriers**   Measures carrier coverage
**Routes / Markets**      Measures network activity

### Load Factor

**Load Factor = Transported Passengers ÷ Available Seats × 100**

It indicates how effectively available passenger capacity is being
utilized.

```

### SQL Skills Demonstrated

* Aggregations
* `GROUP BY`
* `ORDER BY`
* `LIMIT`
* KPI calculations
* Time-based analysis
* Data validation
* Null-safe calculations

\---

# &#x20;Power BI Dashboard

The Power BI report provides interactive airline performance analysis.

### Main Analysis Areas

* KPI cards
* Flight performance
* Passenger trends
* Year / quarter / month analysis
* Airline performance
* Top carrier analysis
* Weekday and calendar analysis
* Country and market analysis
* Interactive slicers and filters
* Dashboard navigation

The report is designed to allow users to move from **high-level KPIs to
detailed operational trends**.

\---

# &#x20;Tableau Dashboard

The Tableau workbook provides a complementary visual analysis of the
airline data.

Key views include:

* Load Factor KPI
* Flights KPI
* Distance KPI
* Passenger KPI
* Seats KPI
* Load Factor trend
* Load Factor by carrier
* Top carrier analysis
* Weekend vs Weekday analysis
* Distance Group flight analysis

\---

# 🔄 End-to-End Workflow

``` text
Raw CSV Data
     ↓
Data Preparation
     ↓
MySQL / SQL Analysis
     ↓
KPI \& Metric Development
     ↓
Power BI + Tableau
     ↓
Business Insights
```

### Process

1. Collect the main and reference datasets.
2. Understand fields, IDs, codes, and business definitions.
3. Load the main data into MySQL.
4. Validate records and calculations using SQL.
5. Prepare data for BI analysis.
6. Create KPIs and calculated metrics.
7. Build Power BI and Tableau dashboards.
8. Compare trends across time, carriers, markets, geography, and
operations.
9. Convert analytical findings into business insights.

\---

# &#x20;Data Validation

Validation is performed across the SQL and BI layers to improve
reliability.

Checks include:

* Record and aggregation validation
* Null-value checks
* Duplicate/uniqueness checks where applicable
* KPI reconciliation
* Carrier and airport consistency
* Time-field validation
* Cross-checking SQL results with dashboard results

The SQL `maindata` table contains **110,851 parsed data records**.

> KPI totals can differ depending on the exact business definition used,
> such as scheduled departures, performed departures, distinct records,
> or another metric definition.

\---

# &#x20;Business Value

The analysis can support:

**Operational Planning** --- identify periods and markets with different
levels of flight activity.

**Capacity Management** --- compare available seats with transported
passengers and monitor utilization.

**Carrier Performance** --- compare carrier contribution and operating
volume.

**Network Analysis** --- understand route, airport, state, country, and
market activity.

**Demand Analysis** --- identify passenger trends across time and
destinations.

**Cargo \& Mail Analysis** --- monitor freight and mail movement.

\---

# &#x20;Tools \& Technologies

Technology                           Purpose

\---

**MySQL / SQL**                      Data storage, querying \& validation
**Power BI**                         Interactive dashboards \& reporting
**Tableau**                          Visual analytics \& dashboards
**CSV**                              Raw and reference data
**Power Query / Data Preparation**   Data transformation

\---

# &#x20;Skills Demonstrated

* SQL Data Analysis
* Data Cleaning \& Preparation
* KPI Development
* Data Validation
* Power BI
* Tableau
* Dashboard Design
* Time-Series Analysis
* Carrier Performance Analysis
* Geographic Analysis
* Route \& Market Analysis
* Business Intelligence
* Business Insight Generation

\---

### Project Workflow in One Line

**Raw Data → Data Preparation → SQL Analysis → KPI Development → Power
BI/Tableau → Business Insights**

\---

## &#x20;Project Type

**Data Analytics / Business Intelligence Portfolio Project**

**Domain:** Aviation / Airline Operations

**Focus:** Flight Operations, Passenger Demand, Capacity Utilization,
Carrier Performance \& Network Analysis

