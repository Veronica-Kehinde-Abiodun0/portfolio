# Veronica Kehinde Abiodun

**GIS and remote sensing analyst, Nigeria.**

&#x20;I turn satellite imagery and open spatial data into maps that answer one question at a time: who is exposed, what is changing, and where help is needed most.

MSc student in Geo-Information Science, University of Ibadan. Based in Ibadan, Nigeria.

Every project below follows the same routine: pull boundaries and imagery in **Google Earth Engine**, then clip, classify, analyse and lay out the map in **ArcGIS Pro**. Each write-up states its limitations next to its result.

## Selected work

|Project|Question|Data|Result|
|-|-|-|-|
|**Gas flaring exposure, Rivers State**|How many people live close enough to an active flare to be exposed?|VIIRS Nightfire 2023, WorldPop 2020, FAO GAUL|About 1.28 million people (roughly 1 in 5 residents) live within 5 km of a flare. Highest in Port Harcourt, Obio/Akpor and Eleme.|
|**Flood susceptibility, Bayelsa State**|Which parts of Bayelsa are most flood-prone?|SRTM 30 m, slope, rainfall, LULC|Weighted overlay (DEM 40%, slope 25%, rainfall 20%, LULC 15%) puts 98.7% of analysed cells in High or Very High risk.|
|**Coastal erosion, Akwa Ibom (2016–2026)**|How has the coastline changed in a decade?|Sentinel-2 dry-season composites, NDWI|Erosion concentrated along the south and southwest coast near Eastern Obolo and Ibeno, with some accretion.|
|**Urban heat island, Lagos**|Which parts of Lagos run hottest?|Landsat 9 Collection 2 Level 2 (ST\_B10)|Heat concentrates in dense urban cores on the mainland and Lagos Island. Vegetated and water zones run cooler.|
|**SAR and optical land cover, Eleyele, Ibadan**|Does fusing radar with optical imagery improve classification?|Sentinel-1 and Sentinel-2, Random Forest|Optical alone reached 95.68% accuracy, fused 94.82%. Fusion lifted water to 100% producer's accuracy and cut built-up commission error.|
|**Health facility accessibility, Nigeria**|Where are healthcare resources most needed relative to population?|NMIS 2014, WorldPop 2020, OCHA boundaries|Facilities-per-100,000 index for all 774 LGAs and at state level, to flag low-access areas.|
|**Drainage network, Ogun State**|How does water move across the landscape?|DEM|Flow direction, stream network and Strahler ordering, plus basin morphometry.|
|**NDVI and deforestation, Cross River Basin**|How intact is vegetation in Nigeria's largest remaining rainforest?|Sentinel-2 NDVI|Dense forest persists in Akamkpa, Boki and Ikom. Bare patches appear near settlements and around Obanliku. A 2016 vs 2026 change version is also built.|

## Methods and tools

* **Remote sensing:** NDVI, NDWI, land surface temperature, SAR and optical fusion, Random Forest classification, change detection
* **GIS analysis:** weighted overlay, buffering, zonal statistics, hydrology and Strahler ordering, focal statistics, raster algebra
* **Platforms:** Google Earth Engine, ArcGIS Pro, Python
* **Data:** VIIRS/EOG, WorldPop, SRTM, Sentinel-1/2, Landsat 9, Nigeria NMIS, OCHA and FAO GAUL boundaries

## How I report results

Each project names what the method cannot say. For example, the 5 km flare buffer is a straight line and not a dispersion model, surface temperature is not air temperature, and two time points are not a time series.

## Contact

Open to GIS analysis, mapping and training work with NGOs and international organisations.

* LinkedIn: https:veronica-kehinde-abiodun
* Email: *veronicakehindeabiodun@gmail.com*

