# Data Note

## Files

| File | Description |
|---|---|
| `Ife_Central_LULC_2026_utm31.tif` | Classified land use/land cover raster of Ife Central LGA |
| `ife_central_boundary_utm31.gpkg` | Ife Central LGA boundary (study area) |

## Land use/land cover raster

- **Format:** GeoTIFF, one band, unsigned 8-bit, LZW compression
- **CRS:** WGS 84 / UTM zone 31N (EPSG:32631)
- **Cell size:** 10 m
- **Dimensions:** 1605 columns × 1595 rows
- **NoData value:** 255
- **Source imagery:** Sentinel-2 Level-2A (ArcGIS Living Atlas), acquired 23–24 January 2026
- **Method:** Supervised Random Forest (Random Trees) classification in ArcGIS Pro 3.7

| Value | Class | Area (ha) | % of classified area |
|---|---|---|---|
| 0 | Water Bodies | 1,342.32 | 9.4 |
| 1 | Developed Area | 4,113.64 | 28.7 |
| 2 | Bare Land | 611.60 | 4.3 |
| 3 | Forest | 4,966.88 | 34.7 |
| 4 | Cultivated Area | 3,276.90 | 22.9 |
| | **Total** | **14,311.34** | **100** |

## Boundary

- **Format:** GeoPackage, one multipolygon feature
- **Layer name:** `ife_central_boundary_utm31`
- **CRS:** WGS 84 / UTM zone 31N (EPSG:32631)
- **Area:** 14,319.87 ha
- **Source:** GRID3 Nigeria LGA boundaries

## Processing

The raster exported from ArcGIS Pro was in Web Mercator (EPSG:3857). It was reprojected to UTM zone 31N using nearest neighbour resampling, which keeps class values unchanged, then clipped to the boundary.

## Limitations

- No accuracy assessment has been done.
- Training data: 26 polygons interpreted visually from the imagery, with no field verification.
- Water Bodies is likely overestimated; only one training polygon was used for it.
- Bare Land may be confused with Developed Area.
- The map is based on a single dry-season scene.
