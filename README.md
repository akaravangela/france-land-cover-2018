# Land Cover Map of France (2018)

![Land cover map of France](france_landcover_2018.png)

A3 map of land cover in metropolitan France and Corsica, made in QGIS.
[Download the PDF](france_landcover_2018.pdf)

## Key figures

Crops cover 43.5% of the country, trees 26.1% and rangeland 21.6%. Built areas cover 6.0%.

## How I made it

**Software:** QGIS 3.44 and LibreOffice Calc.

### 1. Preparing the data
- Loaded the CORINE Land Cover 2018 polygons for metropolitan France and worked in Lambert-93 (EPSG:2154), the official French projection, which uses metres.
- Filtered out the sea (code 523).
- Clipped the polygons to the national boundary, because the dataset extends slightly into neighbouring countries.

### 2. Classifying the land cover
Grouped the detailed CORINE codes into 7 classes with a CASE expression:

| Class | CORINE codes |
|---|---|
| Trees | 311, 312, 313 |
| Rangeland | 231, 321, 322, 323, 324 |
| Crops | all other 2xx |
| Built Area | 1xx |
| Bare Ground | all other 3xx |
| Wetlands | 4xx |
| Water | 5xx |

I removed the polygon outlines, so that small areas stay readable at 1:5,000,000.

### 3. Adding the relief
- Exported elevation data at 500 m resolution and clipped it to the boundary.
- Styled it as a hillshade, with a sun altitude of 60° and a vertical exaggeration of 3.
- Blended it with the colours in Multiply mode, then raised the brightness so the colours still match the legend.

### 4. Calculating the areas
- Calculated the area of each class in km² and as a percentage, with a SQL query written by an AI assistant.

### 5. Charts and layout
- Made the bar and donut charts in LibreOffice Calc, with the same colours as the map.
- Built the A3 page in the QGIS layout editor: map, coordinates, area table, charts, legend, scale bar, north arrow and locator map.
- 
 ## How I used AI

This was a learning project. I worked with Claude, an AI assistant, which guided me step by step and wrote the SQL query and the classification expression. I did the work myself in QGIS and LibreOffice Calc, and checked the result at each step.
Working this way lets me learn new tools quickly and adapt to new technologies, while I stay responsible for the choices and the final result.

## Data sources

- Land cover: [CORINE Land Cover 2018](https://www.statistiques.developpement-durable.gouv.fr/corine-land-cover-0), SDES / Copernicus, European Environment Agency
- Boundary: IGN Admin Express 2018, via [france-geojson](https://github.com/gregoiredavid/france-geojson)
- Elevation: Terrain Tiles, Mapzen / AWS Open Data
- Background: © OpenStreetMap contributors

## Notes

Lake Geneva and some coastal lagoons fall outside the boundary used, so they are not included in the areas.
The page layout was inspired by a land cover map of Benin by Mashford Mahute.

Map by Anna Karavangela, 2026
