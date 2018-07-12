# Data Guidelines

# Data Guidelines

The Safety eDish chart is initialized with JSON data files that match the format created by [d3.csv()](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md).
The chart expects an [ADaM-esque](https://www.cdisc.org/system/files/members/standard/foundational/adam/analysis_data_model_v2.1.pdf) data structure by default but can be customized to work with any dataset that contains one row per participant per time point per measure and includes the required columns and fields specified below.

## Data Specification

| Settings Variable       | Description               | Default | Required? |
|:------------------------|:--------------------------|:--------|:----------|
| id_col                  | Unique Subject Identifier | USUBJID | Y         |
| visitn_col              | Visit Number              | VISITN  | Y         |
| measure_col             | Name of Measure or Test   | TEST    | Y         |
| value_col               | Result or Finding         | STRESN  | Y         |
| unit_col                | Units                     | STRESU  | Y         |
| normal_col_high         | Upper Limit of Normal     | STNRHI  | Y         |
| normal_col_low          | Units                     | STNRLO  | N         |

## Field Specifications

By default, the labels for key eDish lab measures, as defined in `settings.measure_details`, are as follows:

| Column Name   | Field Value                       |
|:--------------|:----------------------------------|
| 'TEST'        | 'Aminotransferase, alanine (ALT)' |
| 'TEST'        | 'Alkaline phosphatase (ALP)'      |
| 'TEST'        | 'Total Bilirubin'                 |


## Settings
No customization is needed to initialize a chart when the `data` object contains all default variables above.
Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `safetyResultsOverTime('body', {}).init(data)`.

All default column names and field values can be customized and additional data mappings (filters, groups, etc.) can up added via custom settings. See the [configuration page](https://github.com/ASA-DIA-InteractiveSafetyGraphics/safety-eDISH/wiki/Configuration) for details. 