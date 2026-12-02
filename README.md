# US Forests Explorer

A simple Web GIS project developed with **GeoServer** to demonstrate the publication and visualization of geographic data representing forest areas across selected US states.

## Study area

<img width="1148" height="734" alt="image" src="https://github.com/user-attachments/assets/a5b7b230-490c-49a6-860c-787f14687927" />
The United States (focusing on forest areas across selected US states within the bounding extent 123.8°W to 85.3°W longitude and 35.7°N to 47.1°N latitude, as well as national US forest administrative boundaries spanning the contiguous United States and Alaska).

## Data Source
Reference US forest boundary data was sourced from the USDA Forest Service Enterprise Data Warehouse (EDW) under the Boundaries topic category in ESRI Shapefile format.
Link: https://data.fs.usda.gov/geodata/rastergateway/bigmap/index.php

## Technologies

- GeoServer
- QGIS
- GeoJSON
- Shapefile
- SLD (Styled Layer Descriptor)
- OGC WMS and WFS

## GeoServer Configuration

| Component | Name |
|---|---|
| Workspace | `us_forests` |
| Data Store | `forest_data` |
| Layer | `forest_areas` |
| Style | `forest_green_style` |

## Dataset Structure

```text
us_forest_areas_illustrative.geojson
```

Feature attributes:

```text
forest_id
forest_name
state
forest_type
area_km2
protection
```

## Services

**WMS – Map visualization**

```text
/geoserver/us_forests/wms
```

**WFS – Geographic feature retrieval**

```text
/geoserver/us_forests/ows
```
## Final Output
<img width="1200" height="582" alt="image" src="https://github.com/user-attachments/assets/183f5663-bc77-4b31-ad01-215b6e445a4e" />
