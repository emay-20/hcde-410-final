# hcde-410-final

# Bus Reliability in Seattle

## Project Overview
The overall goal of this project is to investigate bus reliability across King County Metro routes in Seattle and explore the relationship between access to dedicated bus lanes and on-time performance. I aim to identify the most and least reliable bus routes in Seattle and determine whether routes with greater access to bus lanes have better on-time performance. Hundreds of thousands of people in Seattle rely on the King County Metro bus system to get to work, school, and for other everyday commutes. When buses arrive late, it makes it more difficult for riders to be where they need to be and plan their daily travels.

### Main Research Question:
How does on-time performance vary across different bus routes in Seattle, and to what extent might access to dedicated bus lanes influence on-time performance?

### Additional Research Questions:
- **Q1:** Which routes have the best and worst on-time performance?
- **Q2:** Which routes have the most and least access to bus lanes (% of route covered by transit lane)?
- **Q3:** Do routes with greater access to bus lanes have better on-time performance?

### Methodology & Findings Summary
I used Python to conduct a quantitative analysis of my datasets and examine the relationship between bus-lane coverage and on-time performance across 69 bus routes in Seattle. I used descriptive statistics, interactive maps, and correlational analysis to answer my research questions. I found that both on-time performance and estimated transit-lane coverage varied widely across routes, but there was a very weak relationship between the two variables (r = 0.059).

## How to run it
1. Clone or download this repository.
2. Open the repository in Jupyter Notebook or JupyterLab.
3. Open `FinalReport.ipynb`, which contains my full research 
   report and reproducible code.
4. Make sure the required Python packages are installed. A code cell for installing additional required packages is provided in the Data Setup section of the notebook.
   - pandas
   - geopandas
   - matplotlib
   - shapely
   - numpy
   - folium
   - mapclassify
5. Run all cells in the notebook in order from top to bottom.

## Viewing Interactive Maps
The interactive maps do not display directly on GitHub.
To view and interact with the maps, download the following
HTML files and open them in a web browser.
- [Figure 1: On-Time Performance](ontime_map.html)
- [Figure 2: Distribution of Transit Lanes](lane_map.html)

## Data Sources
### 1. Transit Lanes
- **Source:** [City of Seattle - Transit Lanes](https://data-seattlecitygis.opendata.arcgis.com/datasets/SeattleCityGIS::transit-lanes/about)
- **Description:** Contains geographic data on the locations of transit lanes throughout Seattle. I used this dataset to estimate transit-lane coverage for each bus route.
- **File:** `data/raw/transit_lanes.geojson`
- **Date downloaded:** [11/15/26]
- **Terms of use:** [Seattle Open Data Terms of Use](https://data.seattle.gov/stories/s/Data-Policy/6ukr-wvup/)

### 2. King County Metro Routes
- **Source:** [King County Metro Routes](https://gis-kingcounty.opendata.arcgis.com/datasets/kingcounty::king-county-metro-routes/about)
- **Description:** Contains geographic data representing bus route paths throughout King County. I used this dataset to calculate route lengths and estimate transit-lane coverage.
- **File:** `data/raw/metro_routes.geojson`
- **Date downloaded:** [11/15/26]
- **Terms of use:** [King County GIS Terms of Use and Copyright](https://kingcounty.gov/en/dept/kcit/data-information-services/gis-center/about/terms-conditions-copyrights)

### 3. King County Metro Rider Dashboard
- **Source:** [King County Metro Rider Dashboard](https://kingcounty.gov/en/dept/metro/about/data-and-reports)
- **Description:** Provides bus reliability data, including on-time performance and headway adherence. I manually collected data for November 2025 to November 2026.
- **Files:** `data/raw/ontime_performance.csv` and `data/raw/headway_adherence.csv`
- **Date accessed:** [11/15/26]
- **Terms of use:** [King County Open Data Terms of Use](https://data.kingcounty.gov/terms)


### 4. Seattle City Limits
- **Source:** [Seattle Area Polygon](https://data.seattle.gov/dataset/Seattle-Area-Polygon/f73n-yxcr/about_data)
- **Description:** Contains geographic data representing Seattle's boundaries. I used this dataset to identify bus routes that operate at least partially within Seattle.
- **File:** `data/raw/seattle_city_limits.geojson`
- **Date downloaded:** [12/6/26]
- **Terms of use:** [Seattle Open Data Terms of Use](https://data.seattle.gov/stories/s/Data-Policy/6ukr-wvup/)

## Data Availability
All datasets used in this project are included in the `data/raw/`
folder of this repository. The original data sources and their
respective terms of use are linked above.

## Project License
See the [LICENSE](LICENSE) file for information about this project's license.

## AI Use
I used ChatGPT to help gauge the feasibility of my research question and understand what I would need to do to connect and compare my King County Metro Routes and Transit Lanes datasets. This helped inform the writing of my methodology section, particularly how I would use the geographic data to estimate transit-lane coverage.

I also used ChatGPT to generate all the Python code for my data analysis and visualizations. I used it to debug errors, understand the syntax of the code it generated, and make adjustments to the code/visualizations based on how I wanted to conduct and present my analysis.

In addition, I used ChatGPT to check for major grammatical and spelling errors in my writing, and to draft my README.