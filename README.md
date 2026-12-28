# Land Use/Land Cover Map of Ife Central, Osun State

![Land Use/Land Cover Map of Ife Central](Ife_Central_LULC_Map_2026.png)



## Data
- Sentinel-2 Level-2A (surface reflectance) imagery, accessed through the ArcGIS Living Atlas.
   Scene date: 23-24 January 2026 (dry season).
- GRID3 Nigeria LGA boundary (Ife Central), used to clip the imagery to the study area.

## Tools
ArcGIS Pro 3.7 (Image Analyst: Classification tools, Copy Raster, Clip Raster).
Final map layout exported from ArcGIS Pro; classified raster exported as GeoTIFF for use in QGIS.

## Method
1. **Imagery selection:** Filtered the Sentinel-2 Level-2A layer by date and picked a clear,
   low-cloud January 2026 scene covering the whole LGA.
2. **Preprocessing:** Set the processing template to "None" to keep the raw 16-bit reflectance values
    (not the 8-bit display rendering), copied the raster at 10 m resolution, and clipped it to the Ife Central boundary.
3. **Classification schema:** Five classes: Water Bodies, Developed Area, Bare Land, Forest, Cultivated Area.
4. **Training samples:** 26 hand-drawn polygons, interpreted visually from the imagery:

   | Class | Polygons |
   |---|---|
   | Water Bodies | 1 |
   | Developed Area | 7 |
   | Bare Land | 6 |
   | Forest | 5 |
   | Cultivated Area | 7 |

6. **Classifier:** Supervised, pixel-based classification with **[Random Trees / Random Forest]** using the ArcGIS Pro Classify tool.
7. **Output:** Classified raster symbolized by class, laid out with title, legend, scale bar and north arrow, and exported to PDF and GeoTIFF.

## Results
Spatial pattern: Forest dominates the northern half of the LGA, while Developed Area is concentrated in the south around Ife town. Cultivated Area is scattered through the transition zone between them. Water Bodies appear as small patches, and Bare Land is barely visible on the map.

| Class | Area (ha) | % of LGA |
|---|---|---|
| Water Bodies | 1,342.32 | 9.4 |
| Developed Area | 4,113.64 | 28.7 |
| Bare Land | 611.60 | 4.3 |
| Forest | 4,966.88 | 34.7 |
| Cultivated Area | 3,276.90 | 22.9 |
| **Total** | **14,311.34** | **100** |

Forest is the largest class and dominates the north-west. Developed Area is concentrated in the south, and Cultivated Area is spread through the central and eastern parts.
## Limitations
- Water Bodies (9.4%) is likely overestimated: many scattered pixels among vegetation appear as water, and only one training polygon was used for this class.
- Bare Land has not been validated and may be confused with Developed Area.
