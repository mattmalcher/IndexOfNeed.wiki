<https://stat-xplore.dwp.gov.uk/>
https://github.com/obisargoni/stat_xplore_scraper

# About
The Deparment for Work and Pensions publishes data via the Stat-Xplore platform: https://stat-xplore.dwp.gov.uk/webapi/jsf/login.xhtml

The Stat-Xplore Open Data API allow users to request specific datasets. The API is a <b>JSON REST API<\b>.

# Scripts and Libraries
This repository uses Python libraries to interact with the Open Data API. These libraries were taken from the *stat_xplore_scraper* project: https://github.com/obisargoni/stat_xplore_scraper

The script 'get_stat_xplore_data' calls *stat_xplore_scraper* functions which return Department for Work and Pensions data.

# Data
The *get_stat_xplore_data* script gets the following datasets from the Stat-Xplore API
* Carers Allowance by local authority, quarter and gender
* Personal Inepedence Payments by local authority, month and disability type

# Environment
The *stat_xplore_scraper* library and *get_stat_xplore_data* script were written and tested using <b>Python 3.5.2<\b> and the following modules:
* json (version 2.0.9)
* requests (version 2.18.4)
* pandas (version 0.18.1)
* os