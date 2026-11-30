## About  



This repository provides guidance on the use of Automatic Identification System (AIS) data to members of coastal and ocean-planning communities in the United States. This site focuses on finding and accessing data that originates from the U.S. Coast Guard's Nationwide Automatic Identification System and is hosted by NOAA's Marine Cadastre project. [->](https://marinecadastre.gov/)  

Try the newly cleaned 2024, 2025, and 2026 vessel track GeoParquet 2.0 files (listed below) for some of the most "analysis-ready" open data available for vessel traffic in U.S. waters.

## Retrieve Data

**Custom data orders - for broadcast point data**  
The AccessAIS [application](https://coast.noaa.gov/accessais/) is an easy-to-use, map-driven order system that allows users to extract data for a custom area and timeframe. File format options include CSV and GeoParquet 1.0.

**Bulk data orders - for daily broadcast point data**  
Access the [bulk order](https://hub.marinecadastre.gov/pages/vesseltraffic) site's annual lists to download static files from 2009 onward. Older files use the geodatabase format; newer files are in CSV.

**GeoParquet 2.0 option** 
- 2024, 2025, and 2026 monthly vessel track file [URLs](https://ocmgeodatastor1.blob.core.windows.net/marinecadastre/aistrack/index-aistrack.html)
- Base directory: `https://ocmgeodatastor1.blob.core.windows.net/marinecadastre/aistrack/`
- Monthly vessel track [readme](https://github.com/NOAA-OCM/ocm-marinecadastre-ais-vessel-traffic/blob/main/docs/ais-tracks-readme.md)
- Tested with GeoPandas, gpio, GPQ, GDAL, and DuckDB
- Visit [GeoParquet.org](https://geoparquet.org), [Apache Arrow](https://arrow.apache.org/), and [OGC](https://github.com/opengeospatial/geoparquet) for more details on this cloud-optimized format.

The track features are derived from all broadcast points, and the `vessel_type_name` field was added for readability.

## Map Services

- AIS Vessel Transit Counts 2020 [->](https://coast.noaa.gov/arcgis/rest/services/MarineCadastre/AISVesselTransitCounts2020/MapServer) 
- AIS Vessel Transit Counts 2021 [->](https://coast.noaa.gov/arcgis/rest/services/MarineCadastre/AISVesselTransitCounts2021/MapServer)
- AIS Vessel Transit Counts 2022 [->](https://coast.noaa.gov/arcgis/rest/services/MarineCadastre/AISVesselTransitCounts2022/MapServer)
- AIS Vessel Transit Counts 2023 [->](https://coast.noaa.gov/arcgis/rest/services/MarineCadastre/AISVesselTransitCounts2023/MapServer)
- AIS Vessel Transit Counts 2024 [->](https://coast.noaa.gov/arcgis/rest/services/MarineCadastre/AISVesselTransitCounts2024/MapServer)
- AIS Vessel Transit Counts 2025 [->](https://coast.noaa.gov/arcgis/rest/services/MarineCadastre/AISVesselTransitCounts2025/MapServer)
- AIS Vessel Transit Counts 2026 [->](https://coast.noaa.gov/arcgis/rest/services/MarineCadastre/AISVesselTransitCounts2026/MapServer)

These are REST-based tile cached map services, which are useful to visually explore the coverage and density of annual data from the harbor to a national scale.

## Metadata

- All NOAA OCM AIS products using the InPort [service](https://www.fisheries.noaa.gov/inport/item/55360)
- Nationwide Automatic Identification System Broadcast Points [2026](https://www.fisheries.noaa.gov/inport/item/80362)
- AIS Vessel Tracks [2026](https://www.fisheries.noaa.gov/inport/item/80415)

## Support

MarineCadastre@noaa.gov

## Acknowledgments

U.S. Coast Guard Navigation Center

## License

All content is licensed under the CC0 1.0 Universal public domain dedication.  


---
File owned by NOAA Office for Coastal Management. Last updated: November 25, 2026