# Analysis of accident records involving e-scooters and e-bikes in New York City, 2021–2025 

This repository contains data, analytic code, and findings that support portions of the article, “Brooklyn tops the list of boroughs with the highest number of e-scooter and e-bikes accidents, per analysis" https://docs.google.com/document/d/1UzX3WncT7o0bkvvamLGDp-T5YaoTJhiMaq8ipw5DZJw/edit?tab=t.0, published Monton 12, 05, 2026. Please read that article, which contains important context and details, before proceeding.

## Data

This analysis uses spreadsheets from filtered data from Motor Vehicle Collisions - Crashes and Motor Vehicle Collisions - Vehicles from Open Data.

The spreadsheets come from the following sources:


- NYC Open Data:
  - `Collisions_E-scooter_2021_2025.csv`: Raw data of E-Scooter incidents in  NYC 2021-2025
   - `Collisions_E-bikes_2021_2025.csv`: Raw data of E-Bike incidents in  NYC 2021-2025
   `Borough_Boundaries_20261205.geojson`: contains the geographic boundaries of New York City's five boroughs: Manhattan, Brooklyn, Queens, the Bronx, and Staten Island.
    - `nyc_collisions_2021_2025.csv.csv.gz`: contains NYC motor vehicle collision records from 2021 to 2025.



Each of the spreadsheets contain, among others, the following columns relevant to the analysis:

- COLLISION_ID — Unique identifier for each collision or crash event in New York City, from 2021-2025
- VEHICLE_TYPE — Vehicle category, used to identify e-scooters.
- BOROUGH — NYC borough where the collision was recorded.
- LATITUDE — The geographic coordinate indicating the north–south position of the collision.
- LONGITUDE — The geographic coordinate indicating the east–west position of the collision.


## Methodology

The notebook [`Analysis_escooters_ebikes.ipynb`](notebooks/tktktktk.ipynb) performs the following analyses:

##### Part 1: Data Collection and Preparation

- The analysis uses three datasets covering motor vehicle collisions in New York City between 2021 and 2025:
- E-Scooter Collision Dataset: Records of collisions involving e-scooters.
- E-Bike Collision Dataset: Records of collisions involving e-bikes.
- NYC Motor Vehicle Collision Dataset: A broader dataset containing collision IDs, borough information, geographic coordinates, and other location details.
The datasets were imported into Python using Pandas. The COLLISION_ID field was used as a common identifier to match e-scooter and e-bike records with the corresponding NYC collision records.


##### Part 2: Data Cleaning and Geographic Analysis

- After importing the datasets, I examined missing values, duplicate records, and geographic coordinates.

Some records did not contain borough information (BOROUGH). To recover this information, I used a spatial join in GeoPandas, matching collision coordinates (LATITUDE and LONGITUDE) against a GeoJSON file containing the boundaries of NYC's five boroughs.

The spatial join made it possible to assign borough names to many records that were missing this information. Records with invalid coordinates or coordinates that did not match any borough polygon were excluded from the geographic analysis.

##### Part 3: Data Analysis and Visualization

Finally, I analyzed the geographic distribution of e-scooter and e-bike collisions across NYC's five boroughs.

I calculated the number of collision records associated with each borough, combining the original borough information with the information recovered through the spatial join. I also calculated each borough's percentage of the total assigned records.

Using GeoPandas, I created maps to visualize the geographic distribution of collisions throughout the city and identify areas with higher concentrations of reported incidents.


## Outputs

The output folder contains the CSV file with the number of unique e-scooter and e-bikes by borough:  [`Output/E-scooter_Collisions_by_Borough.csv`](output/tktktk.csv).
 [`Output/E-bike_Collisions_by_Borough.csv`](output/tktktk.csv).

 ## Limitations

 This analysis has several limitations. First, collision records do not necessarily represent unique collision events. A single COLLISION_ID may appear multiple times when more than one e-bike or e-scooter is involved in the same crash. Therefore, the borough-level counts reflect vehicle records rather than the total number of unique collisions.

Additionally, this analysis examines the geographic distribution of reported collisions, not the likelihood of an accident occurring per trip or per rider. Since data on the total number of e-bike and e-scooter trips or users is not available, the findings cannot establish whether one mode of transportation is inherently more dangerous than the other.

Finally, some records had missing or invalid geographic information and could not be assigned to a borough. These records were excluded from the geographic analysis.



## Running the analysis yourself


You can run the analysis yourself. To do so, you'll need the following installed on your computer:

- Python 3
- The Python libraries specified in [`requirements.txt`](requirements.txt)

## Licensing

All code in this repository is available under the [MIT License](https://opensource.org/licenses/MIT). The data file in the output/ directory is available under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0) license. All files in the data/ directory are released into the public domain.

## Feedback / Questions?

Contact Claudia Alizo  at claudia.alizo81@journalism.cuny.edu
