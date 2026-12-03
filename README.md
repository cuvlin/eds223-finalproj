# The (Not So) Great Texas Freeze: Mapping Houston's 2021 Blackout

![Power lines frozen in Texas, February 2021](images/frozen_texas.webp)
*Photo by Matthew T. Rader via [Yale Climate Connections](https://yaleclimateconnections.org/2022/04/people-of-color-disproportionately-lost-power-during-2021-texas-freeze/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*

## About

This repository holds my final project for **EDS 223: Geospatial Analysis & Remote Sensing** at the UCSB Bren School (Master of Environmental Data Science).

In February 2021, Winter Storm Uri and two other winter storms knocked out power for more than 4 million Texans. This project asks:

> **Using geospatial data, to what extent were homes affected by these blackouts in the Houston, Texas area?**

The analysis:

- compares NASA VIIRS night lights imagery from before (Feb 7) and after (Feb 16) the storm
- builds a **blackout mask** from pixels whose light dropped by more than 200 nW·cm⁻²·sr⁻¹
- removes areas within 200 m of highways, so road lighting isn't counted as homes
- counts the OpenStreetMap homes inside the blackout area, about **322,000 homes** in the Houston area

📖 **Read the blog post:** [The (Not So) Great Texas Freeze](https://cuvlin.github.io/posts/2026-12-02-texas-freeze/)

## Repository structure

```
eds223-finalproj
├── README.md
├── blog-post.qmd          # Full analysis and write-up (Quarto, R)
├── images
│   └── frozen_texas.webp  # Header photo for the blog post
└── data                   # Not tracked by git (see Data access)
```

## Data access

The `data/` folder is listed in `.gitignore`, so the data is **not included in this repository** because the files are too large (about 400 MB). To run the code, download each dataset into `data/` at the project root:

| Data | Source | Files used |
|---|---|---|
| Night lights: VIIRS VNP46A1, tiles h08v05 and h08v06, Feb 7 and Feb 16, 2021 | [NASA LAADS DAAC](https://ladsweb.modaps.eosdis.nasa.gov/missions-and-measurements/products/VNP46A1/) | `data/VNP46A1/VNP46A1.A2021038.h08v05.001.2021039064328.tif`<br>`data/VNP46A1/VNP46A1.A2021038.h08v06.001.2021039064329.tif`<br>`data/VNP46A1/VNP46A1.A2021047.h08v05.001.2021048091106.tif`<br>`data/VNP46A1/VNP46A1.A2021047.h08v06.001.2021048091105.tif` |
| Roads (motorways) | [OpenStreetMap via Geofabrik](https://download.geofabrik.de/) | `data/gis_osm_roads_free_1.gpkg` |
| Buildings (residential) | [OpenStreetMap via Geofabrik](https://download.geofabrik.de/) | `data/gis_osm_buildings_a_free_1.gpkg` |
| Census tracts: 2019 ACS 5-year, Texas | [U.S. Census Bureau](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-data.html) | `data/ACS_2019_5YR_TRACT_48_TEXAS.gdb` |

The ACS data is described in the blog post as context for future work but isn't used in the current code.

> **Note:** `blog-post.qmd` reads the data with full paths on my computer (`/Users/cuvlin/Documents/MEDS/eds223/eds223-finalproj/data/...`). To run it on another machine, change those paths to point at your own `data/` folder, for example `here::here("data", "gis_osm_roads_free_1.gpkg")`.

## How to reproduce

1. Clone the repository:
   ```bash
   git clone https://github.com/cuvlin/eds223-finalproj.git
   ```
2. Download the data into `data/` as described above and update the file paths in `blog-post.qmd`.
3. Install the R packages used. The maps use the tmap v4 syntax:
   ```r
   install.packages(c("here", "terra", "sf", "tmap", "tidyverse", "kableExtra"))
   ```
4. Render the post:
   ```bash
   quarto render blog-post.qmd
   ```

The building data is large, so rendering can take 30 minutes or more.

## Author

[Calvin Fu](https://github.com/cuvlin), Master of Environmental Data Science, UC Santa Barbara

## References

### Data

OpenStreetMap contributors. (n.d.). *OpenStreetMap data extracts* [Data set]. Geofabrik GmbH. Retrieved December 2, 2026, from https://download.geofabrik.de/ (Licensed under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/))

Román, M. O., Wang, Z., Sun, Q., Kalb, V., Miller, S. D., Molthan, A., Schultz, L., Bell, J., Stokes, E. C., Pandey, B., Seto, K. C., et al. (2018). NASA's Black Marble nighttime lights product suite. *Remote Sensing of Environment, 210*, 113–143. https://doi.org/10.1016/j.rse.2018.03.017

NASA Level-1 and Atmosphere Archive & Distribution System Distributed Active Archive Center. (n.d.). *VNP46A1: VIIRS/NPP daily gridded Day Night Band 15 arc-second linear lat lon grid night* (Version 1) [Data set]. https://doi.org/10.5067/VIIRS/VNP46A1.001

U.S. Census Bureau. (2020). *2015–2019 American Community Survey 5-year estimates: TIGER/Line with selected demographic and economic data* [Data set]. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-data.html

### Background

February 13–17, 2021 North American winter storm. (2026, November 24). In *Wikipedia*. https://en.wikipedia.org/wiki/February_13%E2%80%9317,_2021_North_American_winter_storm

Harden, J. D. (2018, February 26). Five maps illustrate Houston's racial-ethnic breakdown by neighborhood. *Houston Chronicle*. https://www.chron.com/houston/article/Five-maps-illustrating-Houston-s-racial-breakdown-12711221.php

2021 Texas power crisis. (2026, November 23). In *Wikipedia*. https://en.wikipedia.org/wiki/2021_Texas_power_crisis

YCC Team. (2022, April 19). People of color disproportionately lost power during 2021 Texas freeze. *Yale Climate Connections*. https://yaleclimateconnections.org/2022/04/people-of-color-disproportionately-lost-power-during-2021-texas-freeze/

## Acknowledgements

This project was completed for EDS 223 in the Master of Environmental Data Science program at the UC Santa Barbara Bren School of Environmental Science & Management.
