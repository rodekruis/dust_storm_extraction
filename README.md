# Dust Storm Event Extraction from NOAA Global Hourly / ISD Data

## Overview

This project extracts and analyzes dust storm events from NOAA Global Hourly / ISD-style weather data. It identifies strict dust storm codes from station observations, clusters them into country-level events, and summarizes dust activity by day and year.

## Data Sources

- **NOAA Global Hourly / ISD**: [ISD Overview](https://www.ncei.noaa.gov/data/global-hourly/archive/csv/)
- **WMO Present Weather Codes**: [WMO 4677 Table](https://www.nodc.noaa.gov/archive/arc0021/0002199/1.1/data/0-data/HTML/WMO-CODE/WMO4677.HTM)

## Workflow

1. **User Inputs**: Set directories, dust storm code sets, event clustering rules, and years to process.
2. **Read Metadata**: Load station and country metadata from CSV files.
3. **Extract Observations**: Download and filter station CSVs from NOAA tar.gz archives for selected stations.
4. **Flag Dust Conditions**: Process each CSV to flag strict dust storm observations.
5. **Join Metadata**: Merge flagged observations with station metadata.
6. **Summarize Events**: Cluster observations into country-level events and summarize by day and year.
7. **Export Results**: Save summary CSVs to the output directory.

## Directory Structure

- `input/`: Station and country metadata files.
- `intermediate/`: Flagged dust storm observations by year.
- `output/`: Country-level summaries and event counts.

## Key Parameters

- **STRICT_DUST_CODES**: `{9, 30, 31, 32, 33, 34, 35, 98}`
- **BROAD_DUST_CODES**: Includes additional dust-related codes.
- **event_gap_hours**: Hours between observations to cluster as a single event (default: 24).
- **min_unique_stations**: Minimum stations required to confirm an event.

## Usage

1. Get station metadata [here](https://www.ncei.noaa.gov/pub/data/noaa/isd-history.txt) and country-region CSVs (see below) to the `input/` directory.
2. Run the notebook: `dust storm extraction.ipynb`, cell by cell
3. Adjust parameters as needed for your analysis.
4. Results will be saved in the `output/` directory.

## Outputs

- `dust_country_day_summary.csv`: Daily summary by country.
- `dust_country_events.csv`: Country-level dust storm events.
- `dust_country_year_dust_days.csv`: Yearly dust days by country.
- `dust_country_year_events.csv`: Yearly event counts by country.
- `dust_strict_observations.csv`: All flagged strict dust storm observations.

## Notes

- The extraction uses streaming to handle large archives efficiently in case of large number of years of data 
- Adjust code sets and event rules for your research needs.
- Content example country-region.csv
    ```
    Region,Country,ISO3,ISO2
    West Africa,Nigeria,NGA,NG
    West Africa,Ghana,GHA,GH
    ```