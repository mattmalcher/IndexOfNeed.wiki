<!--- A link to the resource -->
<http://www.localhealth.org.uk/>

# About
A resource provided by Public Health England with a wealth of information on several themes of public health.


# Available Data
## Variables
<!--- A List of the available datasets at the resource -->
|    Theme                                     |    Variable|
|-----------------------------------------------|--|
|  T1 - Our Community  |   Total population (Count)<br>Population aged 65+ years (Count)<br>Income Deprivation - Number (Count)<br>Child Poverty - Number (Count)<br>Older People in Deprivation - Number (Count)<br>Population aged 0-15, 16-24, 25-64, 65+,  85+  years (%)<br>Black and Minority Ethnic (BME) Population (%)<br>Population whose ethnicity is not ‘White UK’ (%)<br>Proficiency in English (% of people who cannot speak English well or at all) (%)<br>Index of Multiple Deprivation (IMD) Score 2015 (IMD score)<br>Income deprivation - English Indices of Deprivation 2015 (%)<br>Fertility Rate (RateIl.000 female pop aged 15-44)<br>Low Birth Weight of term babies (%)<br>Child Poverty - English Indices of Deprivation 2015 (%)<br>Child  Development — age 5 (%)<br>GCSE Achievement (5A*-C inc. Eng & Maths) (%)<br>*Unemployment (%)<br>Long Term Unemployment (Rate / 1,000 working age population)<br>Genera Health -bad or very bad (%)<br>General Health -  bad (%)<br>Limiting long term illness or disability (%)<br>Fuel Poverty (%)<br>Overcrowding (%)<br>Provision of  1 hour or more,  50 hours or more, unpaid care per week (%)<br>Pensioners Living Alone (%)<br>Older People in Deprivation - English Indices of Deprivation 2015 (%)|
| T2 - Behavioural Risk Factors & Child Health    | Deliveries to teenage mothers (%)<br>Emergency admissions in under 5s (Crude rate per 1000)<br>A&E attendances in under 5s (Crude rate per 1000)<br>Admissions for injuries in under 5s, under 15s, 15 - 24 (Crude rate per 10. 000)<br>Never smoked (modelled prevalence. age 15) (%)<br>Occasional smoker (modelled prevalence, age 15) (%)<br>Regular smoker (modelled prevalence, age 15) (%)<br>Obese adults (%)<br>Binge drinking adults (%)<br>Healthy eating adults (%)<br>Obese Children (Reception Year) (%)<br>Children with excess weight (Reception Year) (%)<br>Obese Children (Year 6) (%)<br>Children with excess weight (Year 6) (%)  |
|  T3 - Disease & Poor Health | Emergency Hospital Admissions for Stroke/Heart Attak/Pulmonary Disease<br>Elective Hospital Admissions<br>Incidence of types of cancer Breast/Rectal/Lung/Prostate<br>Hospital Stays for Self Harm<br>Hospital Stays for Alcohol Related Harm<br>Emergency Hospital Admissions for Hip Fracture / Hip Replacement / Knee Replacement  |
|  T4 - Life Expectancy & Causes of Death | Life expectancy at birth for males,females.<br>*Healthy life expectancy for males,females. 2009-2013 (years)<br>*Disability free life expectancy for males. 2009-2013 (years)<br>*Disability free life expectancy for females. 2009-2013 (years)<br>Deaths from all causes. all ages,under 65 years, under 75 years (SMR)<br>Deaths from all cancer. all ages,under 65 years, under 75 years (SMR)<br>Deaths from circulatory disease. all ages, under 75 years  (SMR)<br>Deaths from coronary heart disease. all ages, under 75 years  (SMR)<br>Deaths from stroke. all ages (SMR)<br>Deaths from respiratory diseases. all ages (SMR)  |

## Geographies
LocalHealth covers England only and is available at MSOA granularity.
Note that the files downloaded contain multiple categories in the area code column including:

* MSOA - E02
* Local Authority
  - Unitary Authorities E06
  - Non Metropolitan Districts E07
  - Metropolitan Boroughs E08
  - London Boroughs E09

See further: <https://en.wikipedia.org/wiki/ONS_coding_system>

# Licence Information
<!--- Any information about restrictions which apply to the dataset -->

# Access Methods
<!--- Instructions for how to get at the data -->
The LocalHealth data can be accessed either through the flash applet on the website, or via direct downloads of Spreadsheets.

The web applet can be used to select and download statistics in xls format.
## Links
<!--- Links to useful queries or places on the website -->
A set of csv's, xls and xlsx files which are used to build the graphics on local health can be found at: <http://www.localhealth.org.uk/Spreadsheets/>

On this page the following are perhaps most interesting:
* Theme1 2017.xlsx
* Theme2 2017.xlsx
* Theme3 2017.xlsx
* Theme4 2017.xlsx

The files on this page are updated regularly.

## Scripts
<!--- R or Python scripts for pulling tidy data from the data source -->
An R script which downloads the LocalHealth data and converts it from tall to wide format can be found [here](https://github.com/mattmalcher/IndexOfNeed/blob/master/Datasets/LocalHealth/Scripts/Tall2Wide.Rmd)

This wide csv can be joined to many shapefiles because 'area codes' contains mutiple categories of ONS areas. Tested successfully with MSOA & Local Authorities.
