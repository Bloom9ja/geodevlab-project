# Month 3: Geospatial Python and automation

## THe question
Which wards in my LGA are furthest from a health facility, and how many people live in them?

## What the pipeline does
A single command executes a five-stage geospatial pipeline (load -> prepare -> analyse -> check -> export) to transform raw vector, tabular, and raster inputs into an analysis-ready dataset:
1. Load: Reads ward boundaries, health facility coordinates, and population tables while verifying that layers are non-empty and carry valid Coordinate Reference Systems (CRS).
2. Prepare: Reprojects all vector layers into a unified metric CRS (EPSG:32631) and repairs invalid geometries.
3. Analyse: Computes six ward-level indicators—area (area_km2), health facility count (facilities), distance from ward centroid to nearest facility (nearest_km), percentage of ward area beyond a 2 km service radius (pct_beyond_2km), mean elevation (mean_elev_m), and mean vegetation index (mean_ndvi)—and joins 2024 population estimates (population_2024).
4. Check: Runs automated data-quality assertions to flag facilities falling outside ward boundaries and verify indicator ranges.
5. Export: Outputs a spatial GeoPackage (ward_indicators.gpkg), a summary table (ward_indicators.csv), a choropleth map (facility_reach_map.png), and an execution log (pipeline.log).

## How to run it
1. Clone the repository and run 'uv sync' to install the environment
2. Put the input files in place (see data-notes.md for sources).
3. From the repository root: 'uv run month-03/week-14/pipeline.py'

## Inputs

| File | What it holds |
| --- | --- |
| `data/processed/wards.gpkg` (`wards` layer) | Polygon boundaries and names for all 12 wards in Ibadan North LGA |
| `data/raw/health_facilities.csv` | Point locations (`longitude`, `latitude`) for 41 health facilities |
| `data/raw/ward_population.csv` | 2024 population estimates (`population_2024`) across all 12 wards |
| `data/raw/dem.tif` | Digital Elevation Model (DEM) raster for zonal elevation statistics |
| `data/processed/ndvi.tif` | Normalized Difference Vegetation Index (NDVI) raster for environmental context |

## Findings
Across Ibadan North's 12 wards (total estimated population: 385,800), all 41 mapped health facilities are concentrated in 7 central wards, leaving 5 wards (172,300 residents, or 44.7% of the LGA's population) with zero facilities inside their boundaries. Agbowo is the furthest ward from care—with a centroid distance of 3.87 km to the nearest facility, 100.0% of its area outside a 2 km reach, and the LGA's largest population (52,300)—followed closely by Samonda (3.53 km, 100.0% beyond 2 km, 41,200 residents) and Ashi (2.67 km, 85.3% beyond 2 km, 18,900 residents). By contrast, Sabo (9 facilities), Oke-Aremo (8), and Bodija (7) have 0.0% of their land area beyond 2 km, with Yemetu having the shortest centroid distance to care at 0.12 km.

## Limitations
• Euclidean vs. Network Distance: Distances (nearest_km and the 2 km buffer) are measured straight-line ("as the crow flies") rather than along actual road networks, which underestimates real travel times in dense urban traffic.
• Uniform Population Distribution: Because population is aggregated at the ward level, pct_beyond_2km measures the share of land area outside the 2 km radius rather than the exact share of residents living outside it.
• Facility Capacity & Operational Status: All 41 facilities are weighted equally regardless of facility tier (e.g., primary health centre vs. tertiary hospital), staffing, equipment, or operating hours.
• Border Effects: The dataset only evaluates facilities within Ibadan North LGA; residents in border wards like Agbowo or Samonda may access clinics located in adjacent LGAs (such as Akinyele or Ibadan North-East).

## Weekly work
- [Week 10](week-10/) GeoPandas
- [Week 11](week-11/) CRS and spatial operations
- [Week 12](week-12/) Rasters
- [Week 13](week-13/) Batch Processing
- [Week 14](week-14/) Pipeline