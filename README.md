# COVID-19 Global Insights Dashboard (Power BI)

An interactive Power BI dashboard that analyses COVID-19 cases, deaths and recoveries across 10 countries from January 2020 to December 2021. It is built with Power Query for data preparation and DAX for the measures.

## Dashboard Preview
![Executive Overview](IMAGES/Covid%20Analytics.png)

## Project Overview

The dashboard gives an executive view of the pandemic: how large it was, how fast it grew, and how countries compare once population size is taken into account.

**Headline numbers**
- Total cases: 14.08M
- Total deaths: 257K
- Total recoveries: 10.81M
- Active cases: 3.01M
- Case fatality rate: 1.82%
- Recovery rate: 76.8%

## Key Insights

- India has the highest number of cases (6.82M), but Germany has the highest rate per 100K population (1,016), followed by the United States (895) and Canada (831).
- Monthly cases peaked in January 2021 at about 1.04M. Daily cases across all countries peaked at about 33.9K.
- South Africa has the highest case fatality rate (2.29%) and Brazil the lowest (1.13%).
- The United Kingdom has the highest recovery rate (87.0%) and the United States the lowest (70.3%).
- Asia accounts for 52% of all cases, North America 24%, South America 11% and Europe 10%.
- Cases grew by about 38.5% in 2021 compared with 2020.

## Visuals

- KPI cards: total cases, deaths, recoveries, active cases, case fatality rate and recovery rate
- New cases: daily vs 7-day average (all countries)
- Monthly cases vs deaths (combo chart)
- Cases per 100K population by country
- Case fatality rate by country
- Share of total cases by continent

## Data

Source file: `COVID19_Insights_Analysis_Dataset.xlsx`

| Sheet | Contents |
|---|---|
| DailyStats | Date, CountryCode, NewCases, NewDeaths, NewRecoveries, TotalCases, TotalDeaths, TotalRecoveries |
| Countries | CountryCode, Country, Continent, Population |

The dataset has 10 countries with 731 daily records each. It has no null values or duplicate rows.

## Data Model

- `Countries[CountryCode]` to `DailyStats[CountryCode]` (one-to-many)
- `Calendar[Date]` to `DailyStats[Date]` (one-to-many)
- `Calendar` is a DAX calculated table, marked as the date table

## Key DAX Measures

```
Total Cases = SUM ( DailyStats[NewCases] )
Total Deaths = SUM ( DailyStats[NewDeaths] )
Total Recoveries = SUM ( DailyStats[NewRecoveries] )

Active Cases =
CALCULATE (
    SUM ( DailyStats[TotalCases] )
        - SUM ( DailyStats[TotalDeaths] )
        - SUM ( DailyStats[TotalRecoveries] ),
    LASTDATE ( 'Calendar'[Date] )
)

Case Fatality Rate % = DIVIDE ( [Total Deaths], [Total Cases] )
Recovery Rate % = DIVIDE ( [Total Recoveries], [Total Cases] )

Cases per 100K =
DIVIDE ( [Total Cases], SUM ( Countries[Population] ) ) * 100000

7D Avg Cases =
AVERAGEX (
    DATESINPERIOD ( 'Calendar'[Date], MAX ( 'Calendar'[Date] ), -7, DAY ),
    [Total Cases]
)
```

The `Total*` columns are cumulative, so they are never summed across dates. Daily totals use the `New*` columns, and active cases read the cumulative columns on the last date in the selection.

## Tools Used

- Power BI Desktop
- Power Query
- DAX
- Microsoft Excel

## How to Use

1. Download `covid-analytics.pbix` from this repository.
2. Open it in Power BI Desktop (free).
3. If prompted, point the data source to the Excel file in the `dataset` folder.

## Repository Structure

```
├── covid-analytics.pbix
├── dataset/
│   └── COVID19_Insights_Analysis_Dataset.xlsx
├── IMAGES/
│   └── Overview.png
└── README.md
```

## Author

SHAZA MASHOOD
