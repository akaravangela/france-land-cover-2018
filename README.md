# Land Cover Map of France (2018)

![Land cover map of France](france_landcover_2018.png)

A3 map of land cover in metropolitan France and Corsica, made in QGIS.
[Download the PDF](france_landcover_2018.pdf)

## Key figures

Crops cover 43.5% of the country, trees 26.1% and rangeland 21.6%. Built areas cover 6.0%.

## How I made it

1. Clipped CORINE Land Cover 2018 to the national boundary.
2. Grouped the CORINE codes into 7 classes and chose a colour for each.
3. Added a hillshade from elevation data, blended with the colours so the mountains stand out.
4. Calculated the area of each class with SQL, in Lambert-93 (EPSG:2154).
5. Made the charts in LibreOffice Calc, using the same colours as the map.
6. Built the final page in the QGIS layout editor.

## Data sources

- Land cover: [CORINE Land Cover 2018](https://www.statistiques.developpement-durable.gouv.fr/corine-land-cover-0), SDES / Copernicus, European Environment Agency
- Boundary: IGN Admin Express 2018, via [france-geojson](https://github.com/gregoiredavid/france-geojson)
- Elevation: Terrain Tiles, Mapzen / AWS Open Data
- Background: © OpenStreetMap contributors

## Notes

Lake Geneva and some coastal lagoons fall outside the boundary used, so they are not included in the areas.
The page layout was inspired by a land cover map of Benin by Mashford Mahute.

Map by Anna Karavangela, 2026
