# Urban Vegetation Monitoring in Paris using Sentinel-2 and NDVI

## Project Overview

This academic project explores the evolution of urban vegetation in Paris between 2019 and 2023 using Sentinel-2 multispectral satellite imagery and the Normalized Difference Vegetation Index (NDVI).

The objective is to analyze the spatial distribution and temporal variations of vegetation within the administrative boundaries of Paris.

## Methodology

- Loading and processing multispectral satellite imagery.
- RGB image reconstruction and comparison of normalization methods.
- Comparison between Sentinel-2 imagery and high-resolution orthophotos.
- Geographic masking using the administrative boundaries of Paris.
- NDVI computation and spatial mapping.
- Processing and analysis of 14 satellite acquisitions between 2019 and 2023.
- Time-series analysis and interpretation of seasonal vegetation patterns.

## Results

The preliminary results highlight seasonal variations in vegetation activity:

| Period | Mean NDVI |
|---|---:|
| Winter | 0.21–0.22 |
| Spring and summer | 0.31–0.37 |
| May 2020 | 0.37 |
| June 2023 | 0.35 |

The results do not reveal a clear long-term trend in mean NDVI. However, cloud contamination, weather conditions and the limited number of acquisitions prevent definitive conclusions about changes in vegetation cover.

## Technologies Used

- Python
- NumPy
- Rasterio
- Fiona
- Matplotlib
- Jupyter Notebook
- Sentinel-2 satellite imagery
- Geospatial raster and vector data

## Future Improvements

- Cloud and shadow masking.
- Improved NoData handling.
- Extension of the temporal dataset.
- Quantification of urban vegetation coverage.

## Academic Context

Master 2 academic project in image processing, remote sensing and geospatial data analysis, based on the provided course materials.
