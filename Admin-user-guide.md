There are three admin-oriented sections which can be used to control the system:

1. [Admin UI](#admin-ui) - can be used to edit system data
2. [Prefect UI](#prefect-ui) - useful for monitoring the periodic refresh of observation data 
3. [Tolgee translations app](#tolgee-translations-app) - used to translate the main user interface


## Admin UI

The admin section's main purpose is to allow configuration of properties related to:

- climatic indicators
- spatial regions
- forecast and historical NetCDF datasets
- observation stations and their related measurements

The admin is available at the `<base-url>/admin` path and is protected by an authorization system. Users need 
to provide a suitable `username`/`password` pair in order to gain access to this section.

> [!NOTE]
> ##### Access credentials
> 
> Access credentials to the admin section would have been made available to all relevant parties. If not, please 
> request access

It is divided into the following sections:

1. [Climatic indicators](#climatic-indicators)

2. [Spatial regions](#spatial-regions)

3. [Overviews](#overviews)
    1. [Forecasts](#forecast-overviews)
    2. [Observations](#observation-overviews)

4. [Forecasts](#forecasts)
    1. [Coverage configurations](#forecast-coverage-configurations-fcc)
    2. [Year period groups](#forecast-year-period-groups)
    3. [Models](#forecast-models)
    4. [Model groups](#forecast-model-groups)
    5. [Time windows](#forecast-time-windows)

5. [Historical](#historical)
    1. [Coverage configurations](#historical-coverage-configurations-hcc)
    2. [Year period groups](#historical-year-period-groups)

6. [Observations](#observations)
    1. [Measurements](#observation-measurements)
    2. [Series configurations](#observation-series-configurations-osc)
    3. [Stations](#stations)

Each section starts out by showing a _list page_ that allows searching for the relevant elements, which can then be 
inspected and possibly edited in their corresponding _detail page_.


Before looking at each section, let's introduce the concept of a templated string, which is crucial for editing 
resources via the admin UI.

### Templated strings

Many of the UI fields accept a string with special markers, which are to be substituted by concrete values during 
system runtime. These are named **templated strings**.

For example, a forecast coverage configuration may have the following string as its `thredds_url_pattern` property:

```
{forecast_model_base_path}/{climatic_indicator}_avg_{scenario}_{year_period}_ts19762100_ls_{spatial_region}.nc 
```

The special markers are denoted using curly brackets (_e.g_ `{climatic_indicator}`). At runtime, when the system
is considering a context like:

- `climatic_indicator`: `tas-absolute-annual`
- `forecast_model`: `model_ensemble`
- `scenario`: `rcp26`
- `year_period`: `spring`
- `spatial_region`: `arpa_vfvg`

It will be able to take the templated string and turn it into:

```shell
ensymbc/clipped/tas_avg_rcp26_MAM_ts19762100_ls_VFVG.nc 
```

And then use this rendered string in order to find the respective NetCDF file.

Different system entities recognize different markers when substituting templated strings at runtime, as per the 
following table:

<table>
<thead><tr><th>Properties that can be templated</th><th>Valid patterns</th></tr></thead>
<tbody>
<tr><th colspan="2">Overview forecast series</th></tr>
<tr>
    <td>
        <ul>
            <li>netcdf_main_dataset_name</li>
            <li>lower_uncertainty_netcdf_main_dataset_name</li>
            <li>upper_uncertainty_netcdf_main_dataset_name</li>
            <li>thredds_url_pattern</li>
            <li>lower_uncertainty_thredds_url_pattern</li>
            <li>upper_uncertainty_thredds_url_pattern</li>
        </ul>
    </td>
    <td>
        <ul>
            <li>{climatic_indicator} - Name of the scientific variable</li>
            <li>{scenario} - Value of the forecast scenario</li>
        </ul>
    </td>
</tr>
<tr>
<th colspan="2">Overview observation series</th>
</tr>
<tr>
    <td>
        <ul>
            <li>netcdf_main_dataset_name</li>
            <li>thredds_url_pattern</li>
        </ul>
    </td>
    <td>
        <ul>
            <li>{climatic_indicator} - Name of the scientific variable</li>
        </ul>
    </td>
</tr>
<tr>
<th colspan="2">Forecast coverage configuration</th>
</tr>
<tr>
    <td>
        <ul>
            <li>netcdf_main_dataset_name</li>
            <li>lower_uncertainty_main_dataset_name</li>
            <li>upper_uncertainty_main_dataset_name</li>
            <li>thredds_url_pattern</li>
            <li>lower_uncertainty_thredds_url_pattern</li>
            <li>upper_uncertainty_thredds_url_pattern</li>
            <li>wms_main_layer_name</li>
            <li>wms_secondary_layer_name</li>
        </ul>
    </td>
    <td>
        <ul>
            <li>{climatic_indicator} - Name of the scientific variable</li>
            <li>{forecast_model} - Internal value of the current forecast model
            <li>{forecast_model_base_path} - Base path on the THREDDS server where datasets with the current forecast model are to be searched</li>
            <li>{forecast_model_uncertainties_base_path} - Base path on the THREDDS server where datasets with the current forecast model's uncertainty values are to be searched</li>
            <li>{scenario} - Value of the current forecast scenario</li>
            <li>{spatial_region} - Name the current spatial region</li>
            <li>{time_window} - Value of the current forecast time window</li>
            <li>{year_period} - Internal value of the current year period</li>
        </ul>
    </td>
</tr>
<tr>
<th colspan="2">Historical coverage configuration</th>
</tr>
<tr>
    <td>
        <ul>
            <li>netcdf_main_dataset_name</li>
            <li>thredds_url_pattern</li>
            <li>wms_main_layer_name</li>
        </ul>
    </td>
    <td>
        <ul>
            <li>{climatic_indicator} - Name of the scientific variable</li>
            <li>{decade} - Value of the current historical decade</li>
            <li>{spatial_region} - Name the current spatial region</li>
            <li>{reference_period} - Value of the current historical reference period</li>
            <li>{year_period} - Internal value of the current year period</li>
        </ul>
    </td>
</tr>
</tbody>
</table>


#### Wildcard templated strings

Some properties, in addition to being a templated string, are also able to recognize shell-like wildcard characters. 
These are mainly applicable for dealing with file paths. This means that it is possible to define a filename pattern 
which the system will resolve at runtime. Recognized characters:

- `?`: matches any single character 
- `*`: matches any character and any number of times

Example:

The historical coverage configuration identified by `` has the following `thredds_url_pattern`:

```
cline_yr/{climatic_indicator}_{year_period}_????-????_py85.nc 
```
   
The sequence `????-????` denotes four characters which can have any value, then a single '-' (slash) and then another
sequence of four characters which can take any value. This pattern would be able to accommodate a situation where the
filename of the respective NetCDF file would be updated from a value like `cline_yr/TDd_M01_1992-2023_py85.nc` to
`cline_yr/TDd_M01_1992-2024_py85.nc`.


### Climatic indicators

[[https://github.com/geobeyond/arpav-cline-backend/wiki/images/arpav_cline_climatic_indicators.png]]

In the context of the arpav-cline system, a climatic indicator is a grouping of information which is common to a 
combination of:

- A **scientific variable**, like mean temperature, precipitation, etc.
- A **measure type**, like the absolute value of the variable or climatic anomalies
- An **aggregation period**, like annual, thirty year averages, etc.

All other relevant objects in the system, _i.e._ forecast and historical coverages and observations 
measurements are tied to specific climatic indicators. This is thus the place where it is possible to specify 
such aspects as:

- color palette
- data precision
- unit

Additionally, climatic indicators are where some disambiguation configuration parameters are stored, namely:

- The base path for each forecast model's NetCDF files. For example, int the default `tas-absolute-annual` climatic 
  indicator, NetCDF files related to the `ec_earth_racmo22e` model are stored under `EC-EARTH_RACMO22Eymbc/clipped` 
  while files related to the `model_ensemble` model are stored under `ensymbc/clipped`

- The name by which scientific variables are known in third party observation stations APIs. For example, the ARPAV 
  observations API refers to the mean temperature variable as `TDd` while the ARPAFVG observations API refers to it
  as `TAS`

- The name by which scientific variables are known in the historical datasets' NetCDF files. For example, the 
  historical mean temperature datasets use `TDd` as the name


### Spatial regions

[[https://github.com/geobeyond/arpav-cline-backend/wiki/images/arpav_cline_spatial_regions.png]]

Like its name implies, a spatial region is the spatial delimitation of relevant geographical areas in the context of
the system. Together with a climatic indicator, a spatial region is used to define forecast and historical coverages.
A spatial region's most notable property is its `name`.

[[https://github.com/geobeyond/arpav-cline-backend/wiki/images/arpav_cline_spatial_regions_map.png]]


### Overviews

Overviews are used in the landing page of the frontend in order to provide a succinct status of the region. These are
typically referred to as the _barometro climatico_.

Overview datasets are built to show a temporal series which represents the entire geographical region and therefore do
not have a spatial representation.

##### Forecast overviews

A forecast overview holds relevant information for the system to be able to build a time series of values related to 
forecast data. It is composed of the following properties:

- `climatic_indicator` - The indicator represented in the forecast overview
- `netcdf_main_dataset_name` - Which NetCDF variable holds the relevant data to be gotten by the system. This is a 
  templated string
- `thredds_url_pattern` - The base path for finding the NetCDF file on the THREDDS server. This is a templated string
- `lower_uncertainty_thredds_url_pattern` and `upper_uncertainty_thredds_url_pattern` - Additional base paths for where
  the system can find the respective lower and upper uncertainty NetCDF files. These are templated strings
- `lower_uncertainty_netcdf_main_dataset_name` and `upper_uncertainty_netcdf_main_dataset_name` - Names of the NetCDF 
  variables that have the uncertainty-related data, inside the respective NetCDF files. These are templated strings
- `scenarios` - A list of forecast scenarios for which the system should try to find respective overview coverages


##### Observation overviews

An observation overview holds relevant information for the system to be able to build a time series of values related 
to historical data. It is composed of the following properties:

- `climatic_indicator` - The indicator represented in the historical overview
- `netcdf_main_dataset_name` - Which NetCDF variable holds the relevant data to be gotten by the system. This is a
  templated string
- `thredds_url_pattern` - The base path for finding the NetCDF file on the THREDDS server. This is a templated string


### Forecasts

This section has configurations for forecast-related datasets. The Forecast coverage configurations subsection is where
the actual NetCDF file details are configured. Year period groups, models and time windows are auxiliary configurations.


##### Forecast coverage configurations (FCC)

A **Forecast Coverage Configuration (FCC)** is a set of configuration parameters which allow the system to locate 
and use forecast-related NetCDF files served by a THREDDS server. Each FCC represents a number of NetCDF files by 
means of combining its multiple parameters.

An FCC holds information related to a specific set of climatic indicator and spatial region, 
which are usually combined by means of specifying multiple scenarios and both a forecast model group and also a year 
period group. The following are useful properties of forecast coverage configurations:

- scenarios
- year period group
- forecast model group
- time windows
- observation series configurations
- NetCDF-related properties - These provide configuration for the system to be able to find the actual NetCDF files 
  that have data. All of these are templated strings
  - `netcdf_main_dataset_name`, 
  - `thredds_url_pattern`, 
  - `lower_uncertainty_netcdf_main_dataset_name`, 
  - `upper_uncertainty_netcdf_main_dataset_name`, 
  - `lower_uncertainty_thredds_url_pattern`, 
  - `upper_uncertainty_thredds_url_pattern`
- WMS-related properties - `wms_main_layer_name`, `wms_secondary_layer_name`


###### Forecast coverages (FC)

At runtime the system is able to take the information contained in the existing forecast coverage configurations and
generate **Forecast Coverages (FC)**. Depending on the respective configuration's `scenarios`, `forecast_model_group`, 
`year_period_group` and `time_windows`, a single FCC can be used to generate multiple FCs. While an FCC has templated 
strings and multiple values for some of its properties, a concrete FC has only one value for each property and has all 
its respective properties rendered in such a way in order to make it represent a single NetCDF file.

As an example, the single FCC denoted by the identifier 
`forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble` can be used by the system to generate the 
following 27 forecast coverages:

1. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-winter-tw1`
2. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-winter-tw2`
3. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-spring-tw1`
4. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-spring-tw2`
5. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-summer-tw1`
6. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-summer-tw2`
7. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-autumn-tw1`
8. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-autumn-tw2`
9. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-winter-tw1`
10. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-winter-tw2`
11. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-spring-tw1`
12. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-spring-tw2`
13. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-summer-tw1`
14. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-summer-tw2`
15. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-autumn-tw1`
16. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-autumn-tw2`
17. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-winter-tw1`
18. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-winter-tw2`
19. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-spring-tw1`
20. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-spring-tw2`
21. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-summer-tw1`
22. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-summer-tw2`
23. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-autumn-tw1`
24. `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-autumn-tw2`

Each individual FC contains enough information for the system to be able to retrieve the respective data from a NetCDF 
file, show time series and provide both a WMS layer and a file download.


##### Forecast year period groups

Year period groups represent sets of year periods. These are used to represent the year periods that are valid for 
forecast coverage configurations. As an example, the default system configuration creates the `all_seasons` forecast 
year period group, which is composed of year periods:

- `winter`
- `spring`
- `summer`
- `autumn`

This year period group can then be used in forecast coverage configurations for which there are indeed NetCDF files 
aggregated for all seasons


##### Forecast models

Forecast models represent the climatic models that are used to generate the forecast-related NetCDF files. In the 
context of the system these are mostly useful to define base paths and filenames which are used when locating NetCDF 
files.


##### Forecast model groups

Forecast model groups represent sets of forecast models. These are used to represent the models that are valid for
forecast coverage configurations. As an example, the default system configuration creates the `five_models` forecast
model group, which is composed of forecast models:

- `ec_earth_cclm_4_8_17`
- `ec_earth_racmo22e`
- `ec_earth_rca4`
- `hadgem2_racmo22e`
- `mpi_esm_lr_remo2009`

This forecast model group can then be used in forecast coverage configurations.


##### Forecast time windows

Forecast time windows represent the time window used for generating forecast-related NetCDF files. In the
context of the system these are mostly useful to define base paths and filenames which are used when locating NetCDF
files.


### Historical

This section has configurations for historical datasets. The historical coverage configurations subsection is where
the actual NetCDF file details are configured. Year period groups are auxiliary configurations.


##### Historical coverage configurations (HCC)

An **Historical Coverage Configuration (HCC)** is a set of configuration parameters which allow the system to locate
and use historical NetCDF files served by a THREDDS server. Each HCC represents a number of NetCDF files by
means of combining its multiple parameters.

An HCC holds information related to a specific set of climatic indicator and spatial region,
which are usually combined by means of specifying a reference period and/or possibly a set of decades and also a year
period group. The following are useful properties of historical coverage configurations:

- reference period
- decades
- year period group
- observation series configurations
- NetCDF-related properties - These provide configuration for the system to be able to find the actual NetCDF files
  that have data. All of these are templated strings
    - `netcdf_main_dataset_name`,
    - `thredds_url_pattern`,
- WMS-related properties - `wms_main_layer_name`


###### Historical coverages (HC)

At runtime the system is able to take the information contained in the existing historical coverage configurations and
generate **Historical Coverages (HC)**. Depending on the respective configuration's `decades` and`year_period_group`, 
a single HCC can be used to generate multiple HCs. While an HCC has templated strings and multiple values for some 
of its properties, a concrete HC has only one value for each property and has all its respective properties rendered 
in such a way in order to make it represent a single NetCDF file.

As an example, the single HCC denoted by the identifier `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020`
can be used by the system to generate the following 50 historical coverages:

0. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-all_year-decade_1991_2000`
1. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-all_year-decade_2001_2010`
2. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-all_year-decade_2011_2020`
3. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-winter-decade_1991_2000`
4. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-winter-decade_2001_2010`
5. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-winter-decade_2011_2020`
6. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-spring-decade_1991_2000`
7. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-spring-decade_2001_2010`
8. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-spring-decade_2011_2020`
9. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-summer-decade_1991_2000`
10. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-summer-decade_2001_2010`
11. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-summer-decade_2011_2020`
12. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-autumn-decade_1991_2000`
13. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-autumn-decade_2001_2010`
14. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-autumn-decade_2011_2020`
15. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-january-decade_1991_2000`
16. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-january-decade_2001_2010`
17. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-january-decade_2011_2020`
18. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-february-decade_1991_2000`
19. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-february-decade_2001_2010`
20. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-february-decade_2011_2020`
21. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-march-decade_1991_2000`
22. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-march-decade_2001_2010`
23. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-march-decade_2011_2020`
24. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-april-decade_1991_2000`
25. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-april-decade_2001_2010`
26. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-april-decade_2011_2020`
27. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-may-decade_1991_2000`
28. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-may-decade_2001_2010`
29. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-may-decade_2011_2020`
30. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-june-decade_1991_2000`
31. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-june-decade_2001_2010`
32. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-june-decade_2011_2020`
33. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-july-decade_1991_2000`
34. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-july-decade_2001_2010`
35. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-july-decade_2011_2020`
36. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-august-decade_1991_2000`
37. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-august-decade_2001_2010`
38. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-august-decade_2011_2020`
39. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-september-decade_1991_2000`
40. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-september-decade_2001_2010`
41. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-september-decade_2011_2020`
42. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-october-decade_1991_2000`
43. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-october-decade_2001_2010`
44. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-october-decade_2011_2020`
45. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-november-decade_1991_2000`
46. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-november-decade_2001_2010`
47. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-november-decade_2011_2020`
48. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-december-decade_1991_2000`
49. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-december-decade_2001_2010`
50. `historical-pr-anomaly-ten_year-arpa_v-all_periods-climate_standard_normal_1991_2020-december-decade_2011_2020`

Each individual HC contains enough information for the system to be able to retrieve the respective data from a NetCDF
file, show time series and provide both a WMS layer and a file download.


##### Historical year period groups

Year period groups represent sets of year periods. These are used to represent the year periods that are valid for
historical coverage configurations. As an example, the default system configuration creates the `all_months` forecast
year period group, which is composed of year periods:

- `january`
- `february`
- `march`
- `april`
- `may`
- `june`
- `july`
- `august`
- `september`
- `october`
- `november`
- `december`

This year period group can then be used in historical coverage configurations for which there are indeed NetCDF files
aggregated for all months.


### Observations

This section has configurations for observed measurements and their respective observation stations. The observation 
series configurations subsection is the most relevant section for the purpose of configuring the system.


##### Observation measurements

Observation measurements are gotten from third-party observations web APIs from both ARPA-V and ARPA-FVG. Each 
measurement instance pertains to a climatic indicator and contains the following properties:

- `value` - The quantity measured (ex: `1.4`)
- `date` - When the measurement was obtained in its corresponding station (ex: `Mar 15, 1984`)
- `climatic_indicator` - The climatic indicator being measured (ex: `pr-absolute-annual`)
- `measurement_aggregation_type` - The type of temporal aggregation that has been applied to the measurement (ex: `MONTHLY`)
- `observation_station` - The name of the observation station where the measurement had been made (ex: `Arabba`)

**Observation measurements are not editable via the administration web UI**, they can only be visualized.

Measurements are created by another component of the system, which periodically runs observation refresher tasks. This
component is discussed below in the Prefect UI section.


##### Observation series configurations (OSC)

**Observation series configurations (OSC)** are the means by which observation measurements from stations are 
configured. These consist of a climatic indicator, with an observation measurement aggregation type and a set of 
station managers. For example, some of the default system observation series configurations include:

- `tas-absolute-annual-arpa_v:arpa_fvg-yearly`

   This observation series uses the `tas-absolute-annual` climatic indicator and for observation measurements on 
   stations managed by both ARPA-V and ARPA-FVG with a yearly aggregation.

- `tas-absolute-annual-arpa_v:arpa_fvg-monthly`

  This observation series also uses the `tas-absolute-annual` climatic indicator and also concerns stations managed by 
  both ARPA-V and ARPA-FVG, but this time only storing measurements which have a monthly aggregation type

- `cdds-absolute-annual-arpa_v-yearly`

   This observation series uses the `cdds-absolute-annual` climatic indicator and only looks for measurements in 
   observation stations managed by ARPA-V. It only considers measurements that have a yearly aggregation type.

OSCs can be connected to both forecast and/or historical coverage configurations, allowing the frontend API client to 
request that nearby stations also be included when getting time series. Additionally, in order for an FC or HC to be 
able to provide a related observation stations vector tile layer URL, the respective FCC or HCC must be connected to 
an OSC. In the figure below, which is for the FCC identified by
`forecast-pr-absolute-annual-arpa_vfvgtaa-all_seasons-ensemble`, there is a connection to the OSC identified by 
`tas-absolute-annual-arpa_v:arpa_fvg-seasonal`. This means that forecast coverages generated by this FCC will be able
to tell the frontend API client that it should show the vector tile layer with observation stations that match this OSC
and the system will also look for these stations when processing requests to generate time series.

[[https://github.com/geobeyond/arpav-cline-backend/wiki/images/arpav_cline_fcc_osc_link.png]]


##### Stations

Observation stations are gotten from third-party observations web APIs from both ARPA-V and ARPA-FVG. Each
station is managed by one of the ARPA agencies and contains the following properties:

- `name` - A human-recognizable name for the station (ex: `Vivaro`)
- `code` - an alphanumeric code that can be used to uniquely identify the station (ex: `arpa_fvg-1`)
- `managed_by` - contains the name of the ARPA agency which manages the station (ex: `ARPAFVG`)
- geographical coordinates, `longitude` and `latitude` (ex: `12.7688`, `46.076529`)
- other properties like `altitude` and activity dates

**Observation stations are not editable via the administration web UI**, they can only be visualized.

Stations are created by another component of the system, which periodically runs observation refresher tasks. This
component is discussed below in the Prefect UI section.

> [!note]
> It is possible to blacklist observation stations, which means they will be ignored when refreshing their list from the
> upstream ARPAV and ARPAFVG REST APIs. This is however a static list, which can only be changed via a configuration variable
> which is picked up by the system during initialization.
>
> Blacklisting a station can be done by providing an environment variable named `ARPAV_PPCV__OBSERVATION_STATIONS_BLACKLIST` with its
> value being a JSON array of station codes. This variable must be set in the environment of the service which runs the prefect static
> worker.
>
> Example:
>
> ```shell
> ARPAV_PPCV__OBSERVATION_STATIONS_BLACKLIST='["arpa_fvg-302"]'
> ```
>
> Find more context about this feature in its PR description at:
>
> https://github.com/geobeyond/arpav-cline-backend/pull/422

The observation stations are also made available via a vector tiles API. There is a vector tile layer containing all
observation stations and there are also individual vector tile layers for each climatic indicator's stations. The vector
tile layers can be discovered at the URL:

<https://clima.arpa.veneto.it/vector-tiles/catalog>


These can be used in any software client which has support for vector tile layers, for example QGIS. As an example, 
stations that have data for the `tas-absolute-annual` climatic indicator can be loaded using a URL pattern like:

    http://localhost:8877/vector-tiles/stations_tas_absolute_annual/{z}/{x}/{y}

Which can be made into a visualization like the one shown below, where observation stations managed by ARPA-V are 
colored in blue while those managed by ARPA-FVG are colored in red.

[[https://github.com/geobeyond/arpav-cline-backend/wiki/images/arpav_cline_tas_absolute_annual_stations.png]]


## Prefect UI

As mentioned above in the [observations](#observations) section, the system includes a component which takes care
of periodically refreshing both stations and measurements. This component uses [prefect](https://prefect.io) to
define the tasks and their execution frequency. It includes a web-based user interface that can be used to monitor
execution and also to run tasks manually.

It is available at:

<https://clima.arpa.veneto.it/prefect/ui>

> [!NOTE]
> ##### Access credentials
>
> Access credentials to the prefect UI section would have been made available to all relevant parties. If not, please
> request access

The prefect user interface is made up of several sections, with the most relevant in the context of the system being:

- [Deployments](#deployments)
- [Runs](#runs)


### Deployments

[[https://github.com/geobeyond/arpav-cline-backend/wiki/images/arpav_cline_prefect_deployments.png]]

The deployments section shows which prefect workflows are available for execution and their respective schedule. 
The deployed workflows are described in the next table:

<table>
<thead>
    <tr>
        <th>Workflow</th>
        <th>Execution frequency</th>
        <th>Description</th>
        <th>Artifacts</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td><pre>stations_refresher</pre>stations_refresher</td>
        <td>Every monday, at 01h</td>
        <td>
            For each defined observation series configuration, contacts the respective managers (_i.e._ ARPA-V, 
            ARPA-FVG) web APIs and refreshes existing observation stations
        </td>
        <td>Produces a list of new stations that were created, if any</td>
    </tr>
    <tr>
        <td><pre>measurement_refresher</pre></td>
        <td>Every monday, at 02h</td>
        <td>
            For each defined observation series configuration, contacts the respective managers (_i.e._ ARPA-V, 
            ARPA-FVG) web APIs and refreshes observation measurements for all known stations
        </td>
        <td>Produces a list of new measurements that were created, if any</td>
    </tr>
    <tr>
        <td><pre>station_variables_refresher</pre></td>
        <td>Every monday, at 05h</td>
        <td>
            For every known climatic indicator, refreshes its corresponding observation station vector tile layer
        </td>
        <td>-</td>
    </tr>
</tbody>
</table>

In addition to the periodic executions, each deployed workflow can also be run manually on-demand by going to its
respective row menu and selecting the `quick run` entry - this will schedule a run of the workflow, to be started 
shortly after.


### Runs

This section allows monitoring the status of workflow executions. It displays the logs and execution result of past and
current executions.

[[https://github.com/geobeyond/arpav-cline-backend/wiki/images/arpav_cline_prefect_runs.png]]


##### Run artifacts

Upon selecting a run, its respective _Artifacts_ tab may show additional information about the results, as depicted on 
the previous table. These provide a quick overview of the execution results.

[[https://github.com/geobeyond/arpav-cline-backend/wiki/images/arpav_cline_prefect_artifacts.png]]


## Tolgee translations app

The translations of the system frontend's static strings, like buttons and other static text can be edited using an
integrated [tolgee](https://tolgee.io) instance, which is part of the system. This component is available at:

<https://clima-tolgee.arpa.veneto.it>


> [!NOTE]
> ##### Access credentials
>
> Access credentials to the tolgee UI section would have been made available to all relevant parties. If not, please
> request access

### **1. Access to the platform**

* Visit the site: [https://clima-tolgee.arpa.veneto.it/](https://clima-tolgee.arpa.veneto.it)
* Log in with your credentials.
* Select the relevant project from the dashboard (in our case “arpav”).
<img width="1085" height="395" alt="image" src="https://github.com/user-attachments/assets/e44abe5c-98d6-458e-9bb9-3039914ca1ac" />


---

### **2. Choice of language**
<img width="1315" height="775" alt="image" src="https://github.com/user-attachments/assets/3e132017-8c12-4efe-9c81-bfc4aa33decf" />

* Each project can include multiple languages.
* Select the target language you wish to work on (English or Italian).

---


### **3. Translation using built-in tools**

* Click on a translation field to edit it.
* Tolgee can provide suggestions from:

  * Machine translation (e.g., DeepL, Google Translate).
  * Translation memory (reuse of previous translations).
  * Glossaries or context (if configured).
* You can accept a suggestion or edit manually

---

### **4. Additional features**

* **“Auto-translate all ”**: automatically fills in all untranslated fields with automatic translation.
* **Context view**: if available, screenshots or usage examples are shown to aid understanding.
* **Search and filters**: to quickly locate specific keys or untranslated content

---

### **5. Saving and revising**

* Click **"Save "** after entering a translation.
* If you have permissions, you can mark the translation as **"Revised "**.
* You can add comments for clarification or discussion with other translators.

---

### **6. Deploy**

For deployment to production, as the url clima-tolgee is behind VPN it is necessary to replace the files in the deployment. 
* Export translation files
<img width="254" height="572" alt="image" src="https://github.com/user-attachments/assets/2ef63467-2c9f-4193-a925-5b32714f486d" />

* Click Export
<img width="657" height="392" alt="image" src="https://github.com/user-attachments/assets/ae546bf2-6a4c-458f-802b-31792eb6b281" />

* The resulting file is a zipper file with two files en.json and en.json.
  * en.json should be saved in src\locales\en\translation.json.
  * en.json should be saved in src\locales\ir\translation.json

With these changes made, the deployment can be restarted and the system is updated with the correct translations.

