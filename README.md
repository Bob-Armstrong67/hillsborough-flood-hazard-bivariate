# Population Density and Flood Hazard Exposure — Hillsborough County, FL

## Project Overview
This project presents a **3×3 bivariate choropleth map** created in **ArcGIS Pro** to visualize spatial intersections between residential population density and high-risk flood hazard zones across census tracts in **Hillsborough County, Florida**. Combining demographic data with federal flood hazard boundaries highlights neighborhoods facing compounded human exposure to coastal and riverine flooding.

---

## Methodology & Spatial Workflow
* **Coordinate System & Projection:** Projected all spatial datasets into **NAD 1983 State Plane Florida West (US Feet)** to preserve accurate area and density calculations across census tracts.
* **Demographic Normalization:** Integrated **2024 American Community Survey (ACS) 5-Year** population estimates (Table `B01003`) with U.S. Census **TIGER/Line** tract boundaries and calculated tract-level population density.
* **Flood Hazard Overlay:** Extracted high-risk **Special Flood Hazard Areas (SFHA)**—including FEMA Zones **A, AE, AH, AO, V, and VE**—from the FEMA National Flood Hazard Layer (NFHL) and calculated the percentage of each census tract intersecting high-risk flood zones.
* **Bivariate Classification & Cartography:** Classified both population density and flood hazard percentage into **3×3 quantile breaks**, designing a custom color-blind-accessible bivariate legend to distinguish high-density/high-flood-exposure tracts from low-exposure areas.

---

## Key Findings
* **High-Exposure Corridors:** Census tracts exhibiting both high population density and high SFHA coverage are concentrated along **Tampa Bay**, **Old Tampa Bay**, and low-lying coastal and riverine corridors.
* **Resilience Planning Value:** Separating dense urban tracts with minimal flood overlap from densely populated floodplains helps prioritize stormwater infrastructure, evacuation planning, and hazard mitigation funding.

---

## Data Sources
* **Demographics & Boundaries:** U.S. Census Bureau — 2024 ACS 5-Year Estimates (**B01003**) & TIGER/Line Census Tracts
* **Flood Hazard Data:** Federal Emergency Management Agency (FEMA) — National Flood Hazard Layer (NFHL **S_FLD_HAZ_AR**)

---

## Cartographic Output

### Bivariate Choropleth Map: Population Density vs. SFHA Flood Exposure
![Hillsborough County Bivariate Flood Hazard Map](<Hillsborough Population Density.png>)

---

## Tools & Skills Applied
**ArcGIS Pro** • **Bivariate Choropleth Mapping** • **Spatial Joins** • **Quantile Classification** • **Coordinate Reference Systems (State Plane)** • **FEMA NFHL & ACS Data Integration** • **Cartography & Geovisualization**

