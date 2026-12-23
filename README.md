# Species Habitat Suitability in Rwanda

## Project Overview

This project investigates bird occurrence and habitat suitability in Rwanda based on environmental conditions such as elevation, rainfall, temperature, and forest cover.

The idea comes from an observation that more bird records appear in western Rwanda, particularly around Rusizi, than in Kigali. This raises questions about how environmental conditions influence where birds occur and which areas provide suitable habitats.

Understanding these relationships can help identify suitable bird habitats, examine how much of these habitats is protected, and investigate how forest loss and climate change may affect habitat suitability in the future.

## Research Question

**Which environmental conditions (elevation, rainfall, temperature, and forest cover) best predict bird occurrence in Rwanda, and how might suitable habitats change with forest loss and climate change by 2050?**

## Research Objectives

1. Identify the environmental factors associated with bird occurrence in Rwanda.
2. Map areas of suitable bird habitat and examine their overlap with protected areas.
3. Investigate historical habitat changes associated with forest loss.
4. Explore how climate change may affect suitable bird habitats by 2050.
5. Compare habitat suitability modelling approaches to identify which performs best.

## 1. Data Sources and Description

This project combines bird occurrence records with environmental and geographic datasets.

### 1.1 Bird Occurrence Data – GBIF

The main dataset consists of bird occurrence records from Rwanda obtained through the Global Biodiversity Information Facility (GBIF).

- **Source:** [Global Biodiversity Information Facility (GBIF)](https://www.gbif.org/)
- **Dataset access:** [GBIF Occurrence Search](https://www.gbif.org/occurrence/search)
- **Geographical coverage:** Rwanda
- **Observation period:** 2001–2025
- **Data type:** Bird occurrence records.

The downloaded dataset contains approximately 359,227 records.

Important variables include:

| Variable | Description | Unit / Format |
|---|---|---|
| `gbif_id` | Unique identifier for each record | Identifier |
| `species` | Scientific name of the bird | Text |
| `genus` | Genus classification | Text |
| `family` | Family classification | Text |
| `order` | Taxonomic order | Text |
| `decimal_latitude` | Latitude of the observation location | Decimal degrees |
| `decimal_longitude` | Longitude of the observation location | Decimal degrees |
| `coordinate_uncertainty_meters` | Estimated uncertainty in coordinates | Metres |
| `year` | Year of observation | Calendar year |
| `month` | Month of observation | 1–12 |
| `individual_count` | Number of individuals reported, where available | Individuals |
| `basis_of_record` | How the occurrence was recorded | Categorical |

### 1.2 Environmental and Geographic Data

Environmental datasets will be obtained using the **`geodata` package in R**.

The package provides functions for accessing and downloading geographic and environmental datasets from different data providers.

The planned environmental variables are:

| Variable | Planned source / access method | Unit | Purpose |
|---|---|---|---|
| Elevation | `geodata` package | Metres (m) | Examine the relationship between altitude and bird occurrence. |
| Temperature | `geodata` package (WorldClim) | Degrees Celsius (°C) after checking scaling | Investigate the influence of temperature. |
| Rainfall / precipitation | `geodata` package (WorldClim) | Millimetres (mm) | Examine the relationship between rainfall and bird occurrence. |
| Land cover | Suitable geographic dataset accessed through `geodata`, if available | Categorical classes | Investigate the influence of different land-cover types. |

Additional data sources may be used for:

- **Historical forest loss:** Hansen Global Forest Change.
- **Protected areas:** Protected Planet / World Database on Protected Areas.
- **Future climate projections:** WorldClim CMIP6 climate projections accessed through `geodata`.

## 2. Variable Units and Measurements

The project uses variables with different measurement units and formats.

- Geographic coordinates are measured in decimal degrees.
- Coordinate uncertainty is measured in metres.
- Elevation is measured in metres above sea level.
- Temperature is measured in degrees Celsius after any required conversion.
- Precipitation is measured in millimetres over the relevant period.
- Land cover is represented by categorical classes rather than continuous measurements.
- Observation year and month represent the date of each bird record.

## 3. Data Quality Issues and Challenges

Several data quality issues have been identified in the GBIF dataset.

### 3.1 Missing Values

The initial dataset inspection identified missing values in several variables:

- `species`: 251 missing values.
- `decimal_latitude`: 6 missing values.
- `decimal_longitude`: 6 missing values.
- `coordinate_uncertainty_meters`: 348,126 missing values.

Some records also have missing information about the number of individuals observed.

These missing values are handled according to the purpose of each analysis. Records without geographic coordinates are excluded from spatial analysis because their environmental values cannot be extracted reliably.

### 3.2 Observation Bias

The GBIF dataset contains recorded occurrences rather than confirmed absences.

The number of records in a location may be influenced by:
- Birdwatching and research activity.
- Accessibility of different locations.
- Differences in data collection over time.
- Differences in reporting and uploading records to GBIF.

Therefore, a higher number of observations does not necessarily mean a higher bird population or greater bird abundance.

### 3.3 Environmental Data Challenges

Environmental datasets may have different spatial resolutions, coordinate reference systems, units, and time periods.

These differences will be checked and addressed before combining the datasets.

## 4. Relationship Between Datasets and Data Integration

The project combines biological information from GBIF with environmental information obtained through the `geodata` package and other selected sources.

Each dataset contributes different information:

- GBIF provides the locations where birds have been recorded.
- Elevation data describes the altitude of those locations.
- Temperature data describes the climatic conditions.
- Precipitation data describes rainfall conditions.
- Land-cover data describes the surrounding environmental characteristics.
- Forest-loss data helps investigate historical changes in forest cover.
- Protected-area data helps identify whether suitable habitats overlap with conservation areas.

### 4.1 How the Datasets Will Be Combined

The datasets will be integrated through spatial analysis.

The planned process includes:

1. Preparing the GBIF dataset by selecting records with valid latitude and longitude.
2. Downloading environmental raster datasets using the `geodata` package.
3. Checking coordinate reference systems, spatial coverage, and resolution.
4. Extracting environmental values from raster layers at each bird observation location.
5. Combining the extracted environmental variables with the corresponding bird occurrence records.
6. Using the integrated dataset to investigate relationships between environmental conditions and bird occurrence.

## 5. Repository Structure

The project is organized into folders to separate original datasets, processed data, analysis scripts, and outputs.

```text
species_tracking_project/
│
├── README.md
│
├── raw_data/
│   └── downloaded dataset
│
├── clean_data/
│   ├── rwanda_birds_clean.csv
│   └── rwanda_birds_spatial.csv
│
├── figures/
│   ├── summary_statistics.csv
│   └── observations_by_province.png
│
├── scripts/
│   ├── 0-project_setup.ipynb
│   └── 1-data_cleaning.ipynb
│

```

## 6. Documentation and Reproducibility.

### 6.1 How to Reproduce the Analysis

To reproduce the project:

1. Download the Rwanda bird occurrence dataset from GBIF.
2. Place the original dataset in the `raw_data` folder.
3. Open the project notebook in Google Colab.
4. Connect Google Drive if the project files are stored there.
5. Install and load the required packages.
6. Run the data-cleaning notebook or script first.
7. Run the exploratory data analysis script using the cleaned dataset.
8. Use the `geodata` package to download the required environmental datasets.
9. Continue with spatial analysis and habitat suitability modelling in the documented order.

### 6.2 Main Tools and Packages

- **R:** Data cleaning, analysis, and visualization.
- **Python:** Additional data processing where required.
- **Google Colab:** Development and execution environment.
- **tidyverse:** Data manipulation.
- **ggplot2:** Data visualization.
- **readr:** Importing and exporting datasets.
- **geodata:** Downloading environmental and geographic datasets.
