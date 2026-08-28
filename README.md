# Historical Demographic Analysis: Poltava Governorate (1835–1850)
### Free People vs. Serfs: Social Hierarchy, Land Distribution, and Demographic Resilience

[![View on nbviewer](https://img.shields.io/badge/Render-nbviewer-orange.svg)](https://nbviewer.org/github/mariiakaras/poltava-1850-demographic-analysis/blob/main/final_project_mariia_karas%20(1).ipynb)

---

## Project Overview

In the mid-19th century, the Poltava Governorate presented a stark divide between two social structures: legally free **Cossacks** and landlord-owned **Serfs**. This project processes and analyzes multi-dimensional historical census records spanning 1835 to 1850 to evaluate regional socioeconomic distribution, land equity, and demographic vulnerability across 15 subregions.

---

## Key Technical Highlights & Pipeline

* **Data Engineering & Reshaping:** Cleaned, structured, and normalized multi-level headers across three disparate datasets (1850 population census, 1848 land ownership metrics, and 1835–1850 vital statistics). Automated wide-to-long schema transformations using Pandas `.stack()`, regex character stripping, and forward-fill normalization.
* **Spatial Polygon Digitization:** Built a custom point-annotator using Matplotlib to manually trace and digitize district boundaries from a static 1850 map image, exporting polygon coordinates directly into a structured `GeoJSON` file.
* **Geospatial & Interactive Visualizations:** Merged tabular census aggregates with spatial geometries to construct Folium choropleth maps, Altair interactive dropdown-filtered social distribution charts, and OLS-fitted Plotly scatter plots.

---

## Core Analytical Findings

* **The Geography of Freedom:** Free Cossacks were heavily concentrated in central and northern districts (peaking in Zinkivskyi poviat at ~66%), whereas southern and eastern districts were predominantly dominated by serf estates.
* **The Wealth Paradox (OLS Regression):** Statistical evaluation of land-per-capita metrics revealed that legal freedom did not guarantee wealth—Cossack-dense districts possessed slightly less land per person than areas dominated by noble estates.
* **The 1848 Mortality Crisis:** Time-series analysis of vital statistics ("Demographic Scissors") exposed a catastrophic mortality spike in 1848 where total deaths drastically outpaced births, identifying an unrecorded epidemic/famine wave across the governorate.

---

## Tech Stack

| Domain | Libraries & Tools |
| :--- | :--- |
| **Data Processing** | Python, `pandas`, `numpy` |
| **Spatial & GIS** | `geopandas`, `folium`, Custom GeoJSON Digitizer |
| **Interactive Analytics** | `plotly`, `altair` |
| **Environment** | Jupyter Notebook |

---

## Repository Structure

```text
├── final_project.ipynb   # End-to-end Python pipeline & analysis
├── README.md                              # Project documentation
