<!--- A link to the resource -->
<https://www.nomisweb.co.uk>

# About
<!--- A quick introduction to what the data source is -->
Nomisweb is provided by the Office for National Statistics and contains detailed and up-to-date UK Labour Market statistics.

# Data
## Formats
Nomisweb makes data available via its API and web interface in the following formats:
* csv
* HTML
* JSON SDMX
* JSONstat


## Available Variables

As per the [list on Nomisweb](https://www.nomisweb.co.uk/query/select/getdatasetbytheme.asp?opt=3&theme=&subgrp=) the following Groups of data are available. (The contenttype can be used with the API to get a list of all datasets within each of the groups):


|    Group                                      |    'contenttype' |
|-----------------------------------------------|--|
|  Annual Civil Service Employment Survey       |acses|
|  Annual Population Survey/Labour Force Survey |aps|
|  Annual Survey of Hours and Earnings          |ashe|
|  Business Register and Employment Survey      |bres|
|  Census 1981                                  |census|
|  Census 1991                                  |census|
|  Census 2001                                  |census|
|  Census 2011                                  |census|
|  Claimant count                               |cc|
|  DWP Benefits                                 |dwp|
|  Jobcentre Plus Vacancies                     |vacs|
|  Jobs density                                 |jd|
|  Jobseekers Allowance                         |jsa|
|  Life events                                  |life|
|  Population Estimates/Projections             |pest|
|  Regional Accounts                            |ra|
|  UK Business Counts                           |ukbc|
|  VAT Registrations & Stocks                   |vat|
|  Workforce Jobs (wfj)                         |wfj|


Under these headings there are approximately 1200 datasets. You can see a HTML table of all datasets [here](https://www.nomisweb.co.uk/api/v01/dataset/def.htm).

## Relevant Variables
The following datasets have been identified as relevent to NGO's operating in the UK


## Geographic Granularity
Nomisweb makes a range of geographies available. For this repo we have chosen to focus on Local Authority level statistics. This is available on nomisweb and is referred to by the API as:

`TYPE464  - local authorities: district / unitary (prior to April 2015)`

Where possible, data will be collected for the UK:

`2092957697 United Kingdom`

however many datasets are for a smaller region only (England, Wales etc.)


## Time Series
Different datasets are available for different time periods. The API exposes some clever ways to get the `latest` version or `latest - n` version of any dataset. This repo will focus on methods for obtaining just the latest data.

# Licence Information
<!--- Any information about restrictions which apply to the dataset -->

# Access Methods
<!--- Instructions for how to get at the data -->
## Links
<!--- Links to useful queries or places on the website -->
* [API Documentation](https://www.nomisweb.co.uk/api/v01/help)


## Scripts
<!--- R or Python scripts for pulling tidy data from the data source -->

### R

In this repository there are a number of scripts used for downloading and updating datasets from Nomisweb they can be found
[here](https://github.com/mattmalcher/IndexOfNeed/tree/master/Datasets/Nomisweb/Scripts/R) . These tools are build using the following [R SDMX tool](https://github.com/opensdmx/rsdmx/wiki).
### Python
* [Panda's based extraction tool](https://blog.ouseful.info/2015/03/09/sketching-out-a-python-pandas-remote-data-access-wrapper-for-the-nomis-api/)

* [Demo of a Python Wrapper](https://gist.github.com/psychemedia/b1fadd04af01ccd6a3a1)
