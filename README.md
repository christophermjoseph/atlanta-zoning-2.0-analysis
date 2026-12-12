# Atlanta Zoning 2.0: Draft V2 Analysis

Under Draft V2, 66.8% of housing-capable land in the city of Atlanta, Georgia, only allows for one principal unit to be built by right. This project measures what housing is allowed to be built in Atlanta's Draft V2 using DuckDB and GeoPandas. Here you will find the full code including my two crosswalks, the classification table, and the maps showing what each zoning code allows and where it allows it.

![Map of Draft V2 housing allowed by right](map_a.png)

[Read the full write-up on Substack](https://terrenehq.substack.com/p/the-city-of-atlanta-the-rules-of) 

## What is in the notebook

- Setup and data loading
- Area check and splitting codes
- Handling special districts
- Form and use crosswalks
- Classification
- Results and the map

## Data and Tools
- [Draft V2 layer](https://tsw.maps.arcgis.com/apps/mapviewer/index.html?webmap=e5fcf90256ea4bebac2f50341c1816fc) (December 19, 2025)
- GeoPandas
- DuckDB
- Colab 
