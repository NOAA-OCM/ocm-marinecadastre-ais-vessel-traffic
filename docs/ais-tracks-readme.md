## Automatic Identification System vessel track data for U.S. waters

- Monthly Apache Parquet files hosted on Azure Blob Storage
- GeoParquet 2.0.0, `ZSTD` compression
- Geometry type: `LineString` in well-known binary (WKB) encoding
- Coordinate reference system: World Geodetic System 1984 (WGS 84 / `EPSG:4326`) 
- Time zone: Coordinated Universal Time (`UTC`)
- Downsampled to the nearest whole minute
- Segmented by day, and distance gaps over 1 nautical mile or 30 minutes of time

**Citation:** Martin, Daniel R., Jesse Brass, Matthew Dornback, and Jeremy Fontenault. 2026. Nationwide Automatic Identification System 2026. NOAA Office for Coastal Management. 

**Acknowledgments:** U.S. Coast Guard Navigation Center

**License:** CC0 1.0 Universal
