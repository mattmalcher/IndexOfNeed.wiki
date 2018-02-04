<https://stat-xplore.dwp.gov.uk/>
https://github.com/obisargoni/stat_xplore_scraper

# About
The Deparment for Work and Pensions (DWP) publishes data via the [Stat-Xplore](https://stat-xplore.dwp.gov.uk/webapi/jsf/login.xhtml) platform.

Stat-Xplore contains regularly updated datasets covering many numbers of people accessing the benefit system, often covering the whole of the UK with fine granularity.

The Stat-Xplore Open Data API allow users to request specific datasets. The API is a <b>JSON REST API</b>.

To make use of the Stat-Xplore platform and API new users must create a login. Users are then able to get API keys, which are required when requesting data via the Open Data API.

<b>Please remember that if you encounter any problems accessing data via these scripts the same data can be accessed by anyone via the Stat-Xplore website</b>

# Scripts and Libraries
This repository uses Python libraries to interact with the Stat-Xplore Open Data API. A sort of API for the API.

The [get_stat_xplore_data](https://github.com/mattmalcher/IndexOfNeed/tree/master/Datasets/StatXplore/Scripts/Python/get_stat_xplore_data.py) script makes use of the [stat_xplore_scraper](https://github.com/obisargoni/stat_xplore_scraper) project, calling functions available in these libraries to identify and download Department for Work and Pensions data.

## Example
The [get_attendence_allowance_data](https://github.com/mattmalcher/IndexOfNeed/blob/master/Datasets/StatXplore/Scripts/Python/get_attendence_allowance_data.ipynb) Jupyter Notebook provides a step by step guide to identifying and requesting data from the Stat-Xplore API using the *stat_xplore_scraper* libraries.

# Data
The *get_stat_xplore_data* script gets the following datasets from the Stat-Xplore API
* Carers Allowance by local authority, quarter and gender
* Personal Inepedence Payments by local authority, month and disability type
* Numbers of national insurance registrations quarter local authority of residence and broad nationality

# Requirements
The *stat_xplore_scraper* libraries and *get_stat_xplore_data* script were written and tested using <b>Python 3.5.2</b> and the following modules:
* json (version 2.0.9)
* requests (version 2.18.4)
* numpy (version 1.13.0)
* pandas (version 0.18.1)
* os