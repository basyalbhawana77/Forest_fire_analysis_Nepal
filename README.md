# Forest_fire_analysis_Nepal
This is my capstone project for the Environmental Data Science certificate program.
## Project Description
Forest fires pose a growing threat to Nepal's forest ecosystems, rural livelihoods, and carbon storage, particularly during the hot, dry pre-monsoon season. This capstone project analyzes the spatial distribution, climatic drivers, and economic cost of forest fires across all 77 districts of Nepal from 2015-2025. Using open access satellite and climate datasets, the study maps where and when fires occur most frequently, compares fire incidence inside versus outside protected areas.

## Research Question
Where and When are the forest fires must concentrated across Nepal's districts & PAs, how do rainfall and temperature affect fire frequency?


## Data Source
All raw datasets are stored untouched inside "raw_data/" and processed via reproducible R scripts in "scripts/".
|Data| Description| Source|
| :---| :---: | ---: |
|raw_data/modis_2015_2025_Nepal.csv|forest fire data for nepal from 2015-2025:|https://firms.modaps.eosdis.nasa.gov/country/|
|raw_data| Nepal_climate _data_2015-2025.csv| /https://power.larc.nasa.gov/data-access-viewer/|
|raw_data/geo_Boundaries_NPL-ADM2-all.shp| nepal administrative boundary shapefile|https://data.humdata.org/dataset/geoboundaries-admin-boundaries-for-nepal/resource/b7f062a7-4d8f-49fb-bbc2-4dd6fd30771d|
|raw_data/protected and conserved area.geojson|:satellite data for PCAs|https://data.humdata.org/dataset/unep_wdpca_npl/resource/bcb0ba01-fcbe-4e76-a646-9288276a9e00|
## Key Variables and Units
| Variable| Description| Unit/Format|
| :---| :---: | ---:|
| latitude, longitude|  marking the center of each 1 km * 1 km fire pixel |decimal degree (WGS84) |
| acq_date | Aquisition date | (YYY-MM-DD)|
|brightness| Brightness temperature of the fire pixel | Kelvin |
|(frp) Fire Radiative Power| measuring fire intensity | megawatts |
|confidence| Detection confidence percentage|
|type | Inferred hot-spot classification | (0 = Presumed vegetation fire, 2 = other static land source, 3 = offshore)|
|T2M| Average air temperature at 2 meters above ground | degree celcius|
| T2M_MAX | Maximum air temperature at 2 meters above ground | milimeters|
| PRECTCORR_SUM | Bias-corrected total precipitation | milimeter |
| RH2M | Relative humidity at 2 meters above ground | percent |
| LAT, LON | grid-cell center oordinates | decimal degree|
## Issues Discovered: 
Each file begins with a 9-line metadata header block (-BEGIN HEADER- to -END HEADER-), stores months in wide horizontal columns (JAN–DEC) alongside an annual summary column (ANN), and encodes missing observations as -999.
## How the Datasets Relate and combine
**Temporal Join (Climate + Fire Activity):** Both MODIS fire detections and NASA POWER climate observations cover January 2015 through December 2025. After aggregating daily MODIS fire detections by 'year' and 'month' and reshaping the climate files into tidy long format ('year', 'month', 'parameter'), the two datasets are  left_join(climate_monthly, modis_monthly, by =c('year', 'month')) so every monthly climate observation is paired with it's corresponding national fire count and mean Fire Radiative Power.
**Spatial Join**: Point coordinates(latitude, longitude) in "clean_data/nepal_modis_clean.csv" link spatially to Nepal's 77 district polygons and Protected Area boundaries for district-level and conservation-Zone comparisons.
## Project Description

Forest fires pose a growing threat to Nepal's forest ecosystems, biodiversity, and carbon storage, particularly during the hot, dry pre-monsoon season. This capstone project analyzes the spatial distribution, climatic drivers, and economic costs of forest fires across all 77 districts of Nepal from 2015 to 2025. Using open-access satellite and climate datasets, the study examines where and when fires occur most frequently, evaluates fire activity inside versus outside Protected Areas, and estimates the financial value of carbon lost to burning.

**Research Question:** How do temperature, precipitation, and relative humidity drive spatial and seasonal forest fire patterns across Nepal's 77 districts and Protected Areas (2015–2025), and what is the estimated economic value of the resulting carbon loss?

---

## Repository Structure
Raw datasets are stored off GitHub in Google Drive to keep the repository lightweight. Cleaned datasets, scripts, and generated outputs are organized into dedicated subfolders:
nepal_forest_fire_project/
├── README.md                        # Project overview, data documentation, and reproducibility guide
├── REPORT.md                        # Data narrative and final capstone story outline
├── data/
│   └── processed/                   # Cleaned, analysis-ready CSVs used for EDA and modeling
│       ├── nepal_modis_clean.csv
│       └── nepal_fire_climate_clean.csv
├── outputs/                         # Generated charts, maps, and summary tables
│   ├── monthly_fire_summary.csv
│   ├── seasonal_fire_pattern.png
│   └── temp_vs_fires.png
└── scripts/                         # Numbered R notebooks in execution order
    ├── 0_project_setup.ipynb        # Sets up project folders in Google Drive
    ├── 1_data_clean.ipynb           # Cleans, reshapes, and merges raw fire and climate data
    └── 2_eda.ipynb                  # Generates summary statistics and exploratory plots

## Repository Structure

Raw datasets are stored off GitHub in Google Drive to keep the repository lightweight. Cleaned datasets, scripts, and generated outputs are organized into dedicated subfolders:

```text
nepal_forest_fire_project/
├── README.md                          # Project overview, data documentation, and reproducibility guide
├── REPORT.md                          # Data narrative and final capstone story outline
├── data/
│   └── processed/                     # Cleaned, analysis-ready CSVs used for EDA and modeling
│       ├── nepal_modis_clean.csv
│       └── nepal_fire_climate_clean.csv
├── outputs/                           # Generated charts, maps, and summary tables
│   ├── monthly_fire_summary.csv
│   ├── seasonal_fire_pattern.png
│   └── temp_vs_fires.png
└── scripts/                           # Numbered R notebooks in execution order
    ├── 0_project_setup.ipynb          # Sets up project folders in Google Drive
    ├── 1_data_clean.ipynb             # Cleans, reshapes, and merges raw fire and climate data
    └── 2_eda.ipynb                    # Generates summary statistics and exploratory plots
## How to run the code
All scripts are Google Colab notebooks written in R. Run them in number order:
1. `scripts/0_project_setup.ipynb` creates the project folder and subfolders in
Google Drive.
2. `scripts/1_data_clean.ipynb` reads both raw files, reshapes and joins them, and
writes `clean_data/Forest_fire_analysis_Nepal.csv`.
3. 'scripts/2_eda.ipynb': Reads the clean csvs from clean_data/, computes monthly summary statistics, and exports monthly_fire_summary.csv,
seasonal_fire_pattern.png, and temp_vs_fires.png to results/.
Each notebook mounts Google Drive with one Python cell (`drive.mount()`), then
switches to the R runtime. See the notes at the top of each notebook.
## Data Cleaning steps (1_data_clean>ipynb)
1. Reading & Standardizing Raw Tables
Combined all 11 years MODIS CSV files(2015-2025) into one table and standardized column names to lowercase. Read all 8 regional NASA POWER climate CSVs, skipping the 9-line begin header metadata block (skip = 9). so parameter, year,lat, lon,jan-dec, ANN aligns cleanly across all files.
2. Filtering Active Vegetation Fires and Remove Duplicates
I have filtered MODIS detections to type == 0 to keep only presumed vegetation/forest fires and exclude static non-forest thermal anomalies (such as brick kilns and industrial heat sources).
Dropped low-confidence detections(confidence<30) and row with missing coordinates (!is.na(latitute), !is.na(longitude)). so that thermal noise do not inflate fire counts.
Removed exact coordinate-timestamp duplicates using distinct(latitude, longitude, acq_data, acq_date, acq_time, .keep_all = TRUE)
Parsed acq_date(YYYY-MM-DD) as a Date (as.Date()) and extracted numeric year and month columns (mutate()) for temporal aggregation.
3. Reshaped wide climate Data to tidy long format(pivot_longer())
Reshaped the monthly columns(jan-dec) into long format(year, month, parameter, value) using pivot_longer().
Converted text abbreviations (jan-dec) to numeric months (1-12) using match (month_name, tolower(month.abb)) for calender sorting.
Filtered out missing values (!is.na(value)) and NASA POWER's missing-data sentinel value (value != -999 ), and removed duplicate grid-cell entries (distinct()).
4. Monthly Aggregation and Dataset join
Aggregated cleaned MODIS fire detections (fire_counts, mean_frp) and regional climate records(mean_value by parameter) to the monthly level(year, month).
Joined the monthly climate table and monthly fire summary with left_join(by = c("year", "month")) and checked join completeness with anti_join().
Exported clean_data/nepal_modis_clean.csv and clean_data/nepal_fire_climate_clean.csv by write_csv().
5. Stacking and Header Alignment: Combined all 11 MODIS csvs and 8 NASA POWER climate csvs and standardized all column names to lowrcase.
6. Filtering and Dediplication (filter(), distinct(), mutate()): Retained only presumed vegetation fires (type == 0), removed low-confidence readings (confidence < 30) and missing coordinates, dropped exact coordinate-timestamp duplicates, and parsed acq_date into numeric year and month fields.
7. Tidy Reshaping (pivot_longer()): converted wide monthly climate columns into a single vertical column, stripped out -999 missing-value sentinel codes and removed diplicate grid-cell rows.
8. Monthly Aggregation And Join (group_by(), summarise(), left_join(), anti_join()): summarized monthly fire counts and average FRP, joined them to monthly climate averages by year and month, verified completeness with anti_join(), and exported clean outputs to clean_data/.
## How the Dataset Relate
Temporal Join (Fire + Climate):
Both MODIS fire detections and NASA POWER climate observations cover January 2015 through December 2025. After aggregating daily MODIS detections to monthly totals (year, month) and reshaping the climate data into tidy long format (year, month, parameter), the datasets are joined using left_Join
Spatial Join (Downstream Analysis):Point coordinates (latitude, longitude) in data/processed/nepal_modis_clean.csv will be spatially joined to Nepal's 77 district polygons and Protected Area boundaries using the sf package in R.
## Known Data Issues & Cleaning decisions
Zero-fire Months: Because left-join() keeps all year-month climate rows, months with zero recorded forest fires(such as peak monsoon months) retain NA in fire count rather than being dropped.
Spatial files reserved for analysis stage: District boundaries(geoBoundaries-NPL-ADM2-all) and Protected Area polygons(protected & conserved area.geojson) remain untouched in raw_data/ and will be spatially joined to nepal_modisclean.csv in scripts/2_analysis.ipyn.
## Exploratory Data Analysis
Initial exploratory analysis in scripts/2_eda.ipynb produces results/monthly_fire_summary.csv,
results/seasonal_fire_pattern.png &
results/temp_vs_fires.png
**Key Findings** Forest fire activity in Nepal is overwhelmingly concentrated in hot, dry pre-monsoon window(March-April), peaking sharply in April when maximum temperatures rise above 25 degree celcius and relative humidity drops, before collapsing to near zero during the June-september summer monsoon when heavy rainfall saturates forest fuels.
## Data Hygiene Rule:
No scripts ever modifies files in raw_data/.
## Status and Next Steps
Completed: project directory setup(0_project_setup.ipynb), raw data documentation, and data cleaning/merging pipeline(1_data_clean.ipynb)
Next Steps: Build scripts/2_analysis.ipynb to spatially join nepal_modis_clean.csv with Nepal's 77 district and protected Area, estimate district-level carbon losses(CO2e) and economic costes, and generate maps and plots in figures/.



