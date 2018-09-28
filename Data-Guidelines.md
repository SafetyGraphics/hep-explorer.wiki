# Data Guidelines

The Safety eDish chart is initialized with JSON data files that match the format created by [d3.csv()](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md).
The chart expects an [SDTM-esque](https://www.cdisc.org/standards/foundational/sdtm) data structure by default but can be customized to work with any dataset that contains one row per participant per time point per measure and includes the required columns and fields specified below. The [ADaM data standard](https://www.cdisc.org/system/files/members/standard/foundational/adam/analysis_data_model_v2.1.pdf) is also supported as shown in this test page: [Settings](https://github.com/ASA-DIA-InteractiveSafetyGraphics/safety-eDISH/blob/master/test/index.js#L14-L48), [eDish Graphic](https://asa-dia-interactivesafetygraphics.github.io/safety-eDISH/test/). 

Note that all loaded data is used the calculate the maximal values for the eDish and mDish plots. It is left for the user to subset out visits that are not of clinical interest (e.g. pre-baseline visits, post-study follow-up)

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

By default, the expected labels for key eDish lab measures, as defined in `settings.measure_details`, are as follows:

| Column Name   | Field Value                       |
|:--------------|:----------------------------------|
| 'TEST'        | 'Aminotransferase, alanine (ALT)' |
| 'TEST'        | 'Alkaline phosphatase (ALP)'      |
| 'TEST'        | 'Total Bilirubin'                 |


## Settings
No customization is needed to initialize a chart when the `data` object contains all default variables above.
Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `safetyedish('body', {}).init(data)`.

All column names and field values can be customized and additional data mappings (filters, groups, etc.) can be added using custom settings. See the [configuration page](https://github.com/ASA-DIA-InteractiveSafetyGraphics/safety-eDISH/wiki/Configuration) for details. 