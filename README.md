# Urban Heat Around LA28 Olympic Facilities

## About

Los Angeles will host the 2028 Summer Olympic and Paralympic Games (LA28) in July and August, during peak summer heat. Heat is a major concern for athletes, workers, and spectators, and LA28 has pledged to include shade planning and heat mitigation in its preparations for the Games. Additionally, with climate change, LA can expect to have warmer temperatures and more frequent heat waves. 

This repository contains a geospatial analysis, completed for EDS 220: Working with Environmental Datasets at the UCSB Bren School of Environmental Science & Management, that uses Landsat surface temperature data from August 21, 2026 to ask: which LA28 competition facilities sit in areas hotter or cooler than the Los Angeles urban area as a whole, and by how much?

The analysis:

- searches the Microsoft Planetary Computer STAC catalog for nearly cloud-free summer 2026 Landsat scenes and selects one that covers all 19 facilities,
- converts the Landsat surface temperature values to degrees Celsius using the scale and offset from the STAC metadata,
- calculates each facility's average surface temperature within 500 m and its difference from the urban average, and
- visualizes the results with a bar plot and a labeled map over a satellite basemap.

Surface temperature is not air temperature: it shows where the built environment stores heat, and where shade or vegetation would help, but not exactly how hot people feel.

## Repository Structure

```
Urban-heat-around-LA28-Olympic-facilities
│   README.md                        # Overview of the repository
│   .gitignore
│
├── notebooks
│   └── la28-urban-heat.ipynb        # Surface temperature analysis around LA28 facilities
│
└── data                             # Not tracked by git; see Data section
```

## Data

The data is not stored in this repository. To run the notebook, download the files below and place them in a `data/` folder at the root of this repository.

- **LA28 facilities** (`la28-facilities.csv`): The approximate coordinates of the 19 permanent, on-land LA28 competition facilities in the Los Angeles area, compiled by the EDS 220 course from the official LA28 venue list and cross-referenced with Wikipedia. Available in the EDS 220 course data directory.
- **Los Angeles urban area** (`tl_2026_us_uac20/`): The U.S. Census Bureau's 2026 TIGER/Line shapefile of 2020 Census urban areas, from which the notebook selects the Los Angeles--Long Beach--Anaheim, CA urban area. Download the "Urban Areas" layer from the [2026 TIGER/Line Shapefiles page](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html) and unzip it into `data/`.
- **Landsat Collection 2 Level-2 surface temperature:** Accessed directly in the notebook through the [Microsoft Planetary Computer STAC catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2) (collection `landsat-c2-l2`, asset `lwir11`), so there is nothing to download.

The notebook also uses the `contextily` and `adjustText` Python packages for the final map.

## Author

Kailani Latimer ([GitHub](https://github.com/kailani-boop))

## References

- EDS 220: Working with Environmental Datasets. Final project instructions: [https://meds-eds-220.github.io/MEDS-eds-220-course/assignments/final-project.html](https://meds-eds-220.github.io/MEDS-eds-220-course/assignments/final-project.html)
- Esri. (2026). *World Imagery* [Basemap]. Sources: Esri, i-cubed, USDA, USGS, AEX, GeoEye, Getmapping, Aerogrid, IGN, IGP, UPR-EGP, and the GIS User Community. Accessed via `contextily`.
- U.S. Geological Survey. (2026). *Landsat Collection 2 Level-2* [Dataset]. Accessed via Microsoft Planetary Computer. [https://doi.org/10.5066/P9OGBGM6](https://doi.org/10.5066/P9OGBGM6)
- Microsoft Open Source, McFarland, M., Emanuele, R., Morris, D., & Augspurger, T. (2022). *microsoft/PlanetaryComputer: October 2022* (2022.10.28). Zenodo. [https://doi.org/10.5281/zenodo.7261897](https://doi.org/10.5281/zenodo.7261897)
- U.S. Census Bureau. (2026). *TIGER/Line shapefiles: 2020 Census urban areas* [Dataset]. [https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html)
- LA28. (2026). *Venues*. [https://la28.org/en/games-plan/venues.html](https://la28.org/en/games-plan/venues.html)
- Wikipedia contributors. (2026). *Venues of the 2028 Summer Olympics and Paralympics*. Wikipedia. [https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics](https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics)
- UCLA Luskin Center for Innovation. (2025, July 16). *UCLA teams up with USC and civic partners to cool the Los Angeles region*. UCLA Newsroom. [https://newsroom.ucla.edu/releases/ucla-usc-civic-partners-shade-los-angeles](https://newsroom.ucla.edu/releases/ucla-usc-civic-partners-shade-los-angeles)