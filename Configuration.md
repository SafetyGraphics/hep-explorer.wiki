# Configuration Overview

The most straightforward way to customize the Safety Outlier Explorer is by using a configuration object whose properties describe the behavior and appearance of the chart. Since the safety eDish is a Webcharts `chart` object, many default Webcharts settings are set in the [defaultSettings.js file](https://github.com/ASA-DIA-InteractiveSafetyGraphics/safety-eDISH/blob/master/src/defaultSettings.js) as [described below](#webcharts-settings). Refer to the [Webcharts documentation](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) for more details on these settings.

In addition to the standard Webcharts settings several custom settings not available in the base Webcharts library have been added to facilitate data mapping and other custom functionality. These custom settings are described in detail below. All defaults can be overwritten by users.

# Renderer-specific settings

## settings.id_col
`string`

unique identifier variable name

**default:** `"USUBJID"`


## settings.value_col
`string`

result variable name

**default:** `"STRESN"`


## settings.measure_col
`string`

measure variable name

**default:** `"TEST"`


## settings.unit_col
`string`

measure unit variable name

**default:** `"STRESU"`


## settings.normal_col_low
`string`

LLN variable name

**default:** `"STNRLO"`


## settings.normal_col_high
`string`

ULN variable name

**default:** `"STNRHI"`


## settings.visitn_col
`string`

Visit number variable name

**default:** `"VISITN"`


## settings.visitn_col
`string`

Visit number variable name

**default:** `"VISITN"`


## settings.baseline_visitn
`string`

Value of baseline visit number. Used to calculate mDish. 

**default:** `"1"`

## settings.filters
`array`

an array of filter variables and associated metadata

**default:** none

### settings.filters[].value_col
`string`

Variable name

**default:** none

### settings.filters[].label
`string`

Variable label

**default:** none

## settings.details
`array`

an array of ID-level variables and associated metadata

**default:** Automatically uses values specified in `settings.id_col`, `settings.group_cols` and 
`settings.filters`

### settings.details[].value_col
`string`

Variable name

**default:** Automatically uses values specified in `settings.id_col`, `settings.group_cols` and 
`settings.filters`

### settings.details[].label
`string`

Variable label

**default:** Automatically uses values specified in `settings.id_col`, `settings.group_cols` and 
`settings.filters`

## settings.group_cols
`array`

an array of grouping variables and associated metadata

**default:** none

### settings.group_cols[].value_col
`string`

Variable name

**default:** none

### settings.group_cols[].label
`string`

Variable label

**default:** none
