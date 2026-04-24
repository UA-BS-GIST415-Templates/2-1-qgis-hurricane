# Assignment: Hurricane Forecast Map
## Worth: 40 Points

## Overview

The National Hurricane Center (NHC) issues advisories every six hours during active tropical storms, releasing shapefiles with each advisory that show the projected forecast track, the cone of uncertainty, and the historic path to date. They also publish daily wind speed probability products showing the forecasted likelihood of 34-, 50-, and 64-knot sustained winds across affected areas.

In this assignment you will download real NHC advisory data for **Hurricane Ida (2021)**, combine it with boundary and ocean data, and produce a professional-quality hurricane forecast map in QGIS using multiple symbology techniques.

## Deliverable

Submit a Pull Request merging a branch named `assignment` into `master`. Your branch must contain:

| File | Points |
|------|--------|
| `screencap_hurricane.png` | 38 pts (see rubric below) |
| Pull Request created with description | 2 pts |

---

## Step 0 — Create Your Working Branch

Clone this repository using GitHub Desktop. Create a new branch named `assignment` and do all your work there.

---

## Step 1 — Download NHC Advisory Data for Hurricane Ida

Hurricane Ida made landfall in Louisiana on **August 29, 2021**. You will use an advisory from just before landfall.

### 1a. Find the Advisory Archive

Go to the [NHC Tropical Cyclone Advisory Archive](https://www.nhc.noaa.gov/archive/2021/) and click on **Hurricane Ida** (Atlantic basin, storm code AL09). This opens Ida's advisory archive page.

### 1b. Select a Pre-Landfall Advisory

Use the **Graphics Archive** section to pick an advisory from **August 27 or 28, 2021** (before landfall on the 29th). Note the advisory number (e.g., Advisory 18 or 20). The advisory number and date must match across both datasets you download below.

![Forecast advisories archive example](hurricane_laura_forecast_advisories.png)

### 1c. Download the Forecast Track Shapefiles

Go to [nhc.noaa.gov/gis/](https://www.nhc.noaa.gov/gis/) → **Advisory Forecast Track, Cone of Uncertainty, and Watches/Warnings** → select year **2021**.

Find the zip file matching your chosen advisory. The filename format is: `al092021_5day_###.zip` where `###` is the three-digit advisory number (e.g., `al092021_5day_018.zip`).

Download and unzip the file. You will find four shapefiles — you need:
- `*_pts.shp` — forecast track point positions (individual forecast locations)
- `*_lin.shp` — forecast track line (the path)
- `*_pgn.shp` — cone of uncertainty polygon

![Advisory archive file listing example](hurricane_laura_advisory_archive.png)

### 1d. Download the Wind Speed Probability Shapefile

Still on the [GIS Products page](https://www.nhc.noaa.gov/gis/), scroll to **Wind Speed Probabilities** → select year **2021**.

Find the file matching your advisory date. The filename format is: `YYYYMMDDHH_wsp64knt120hr_5km.zip`

You only need the **64-knot wind speed probability** shapefile (the highest wind speed tier). Download and unzip it.

---

## Step 2 — Download Ancillary Boundary Data

Ancillary boundary and ocean data for this project is available on **D2L** (download `data.zip` from the Module 2 content page). Unzip the file — it contains:

- **US States:** `data/states/cb_2017_us_state_5m.shp`
- **World Countries:** `data/countries/ne_50m_admin_0_countries.shp`
- **World Oceans:** `data/water/simplified-water-polygons-complete-3857.shp`

> **Alternative for ocean data:** If the D2L file is unavailable, download the simplified water polygons directly from [osmdata.openstreetmap.de/data/water-polygons.html](https://osmdata.openstreetmap.de/data/water-polygons.html).

---

## Step 3 — Build the Map in QGIS

Load all your layers into QGIS and apply the following symbologies. Use the example map below as a visual reference:

![Example hurricane map](hurricane_sergio_map.png)

### Required Symbologies (Rubric)

| Layer | Symbology | Points |
|-------|-----------|--------|
| World Countries | Simple Fill — solid color (e.g., light tan or gray) | 6 pts |
| US States | Simple Fill — **hatched** pattern (to visually distinguish from countries) | 6 pts |
| World Oceans | Simple Fill — solid blue | 4 pts |
| 64-kt Wind Speed Probabilities | **Categorized** symbology with a color ramp (classify by probability percentage) | 8 pts |
| Cone of Uncertainty (`*_pgn.shp`) | Semi-transparent fill to show the forecast uncertainty area | 4 pts |
| Forecast Track Line (`*_lin.shp`) | Single line symbol | 4 pts |
| Forecast Track Points (`*_pts.shp`) | **Custom SVG marker** for the hurricane icon | 6 pts |

**Hurricane SVG icon:** Download from [Wikimedia Commons](https://upload.wikimedia.org/wikipedia/commons/e/e3/Hurricane_north.svg) and save it locally. In QGIS Layer Properties → Symbology, choose `SVG marker` and browse to the downloaded file.

### Map Layout Tips
- Add a title, legend, scale bar, and north arrow using the Print Layout composer
- Set the map extent to cover the Gulf of Mexico and US Gulf Coast
- Make sure all layer CRS are consistent (reproject to EPSG:4326 or a suitable projected CRS if needed)

---

## Step 4 — Export and Submit

Take a screenshot of your completed QGIS map and name it `screencap_hurricane.png`.

Commit the file to the `assignment` branch, push to GitHub, and open a Pull Request from `assignment` → `master` with a description of your map. Do not merge — leave the PR open for instructor review.
