# Introduction


# Local Authority Districts (LAD's)

The initial iterations of this repository will focus on Local Authority Areas.

The UK data service and InFuse offer a 2011 shapefile of Local authorities here: [UKDS Local Authorities](https://borders.ukdataservice.ac.uk/easy_download.html)

A modified version of this 2011 shapefile where the census merged districts have been split into their constituents can be found here: [UKDS Local Authorities \(Unmerged\)](https://github.com/mattmalcher/IndexOfNeed/blob/master/Boundaries/Local%20Authorities/Shapefile/LocalAuth.zip)

Being from 2011 makes these shapfiles good for use with census data. However, a few ONS codes (and presumably the associated boundaries) have changed since then, this can cause some issues with joins if you aren't careful.

| LAD                 | LAD11CD   | LAD16CD    |
|                   --|         --|          --|
|  East Hertfordshire | E07000097 |  E07000242 |
|  Welwyn Hatfield    | E07000104 |  E07000241 |
|  Stevenage          | E07000101 |  E07000243 |
|  St Albans          | E07000100 |  E07000240 |

The ONS Open Geography Portal provides a 2016 shapefile for more recent datasets here: [ONS Local Authorities](http://geoportal.statistics.gov.uk/datasets/local-authority-districts-december-2016-full-clipped-boundaries-in-the-uk-wgs84)


# ONS Lookups
The Local Authorities can be cross referenced to multiple other types of area using
lookups provided by the ONS:

* [OA to LSOA to MSOA to LAD's](http://geoportal.statistics.gov.uk/datasets?q=Postcode%20to%20Output%20Area%20to%20Lower%20Layer%20Super%20Output%20Area%20to%20Middle%20Layer%20Super%20Output%20Area%20to%20Local%20Authority%20District%20Lookup&sort=name)

* [Postcode to OA to LSOA to MSOA to LADS](http://geoportal.statistics.gov.uk/datasets?q=Local%20Authority%20District%20to%20NUTS3%20to%20NUTS2%20to%20NUTS1%20Lookup&sort=name)



# Clinical Commissioning Groups
WIP
