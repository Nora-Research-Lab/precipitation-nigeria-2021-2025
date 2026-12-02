<p align="center">
  <a href="https://github.com/Nora-Research-Lab">
    <img src="https://img.shields.io/badge/GitHub-NORA%20Research%20Lab-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://huggingface.co/NoraResearchLab">
    <img src="https://img.shields.io/badge/Hugging%20Face-NoraResearchLab-FFD21E?style=for-the-badge&logo=huggingface&logoColor=yellow" alt="Hugging Face"/>
  </a>
  <a href="https://www.linkedin.com/company/nora-research-lab">
    <img src="https://img.shields.io/badge/LinkedIn-NORA%20Research%20Lab-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://x.com/noraresearchlab">
    <img src="https://img.shields.io/badge/X-@noraresearchlab-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/>
  </a>
</p>

<p align="center">
  🌐 <a href="https://www.noraresearchlab.site">www.noraresearchlab.site</a>
</p>

# Precipitation in Nigeria 2021‑2025

> Dataset and analysis of annual and monthly precipitation over Nigeria from 2021 to 2025.

## 🔗 Quick Links

- [🌐 Website](https://www.noraresearchlab.site)
- [📰 Project update](https://www.noraresearchlab.site/#/publication/precipitation-nigeria-2021-2025)
- [🤗 Hugging Face](https://huggingface.co/datasets/NoraResearchLab/precipitation-nigeria-2021-2025)
- [💻 GitHub](https://github.com/Nora-Research-Lab/precipitation-nigeria-2021-2025)
- [💼 LinkedIn](https://www.linkedin.com/company/nora-research-lab)

## Overview
This repository contains a complete research archive on precipitation in Nigeria for the period 2021‑2025.  The data are derived from the CHIRPS daily precipitation product (UCSB‑CHG/CHIRPS/DAILY) and include time‑series, spatial statistics, and visualizations.

## Contents
| File | Description |
|------|-------------|
| `precipitation-in-nigeria-from-2021-2025-research-report.pdf` | Full PDF report with executive summary, methodology, and figures.
| `precipitation-in-nigeria-from-2021-2025-report.json` | Structured JSON record of the research.
| `maps/map_study_area.png` | Map of the study area.
| `maps/map_mean.png` | Map of mean precipitation.
| `maps/map_last_year.png` | Map of precipitation for the last year of the record.
| `charts/chart_timeseries.png` | Time‑series chart of area‑mean precipitation.
| `charts/chart_annual_trend.png` | Annual trend chart.
| `charts/chart_monthly_climatology.png` | Monthly climatology chart.
| `charts/chart_distribution.png` | Distribution of precipitation values.
| `charts/series/annual-aggregation.csv` | Annual mean, max, and min values.
| `charts/series/monthly-climatology.csv` | Monthly mean and median.
| `charts/series/spatial-value-distribution.csv` | Distribution of grid‑cell precipitation.
| `datasets/csv/original_pixel_sample.csv` | Sample pixel values.
| `datasets/csv/derived_pixel_sample.csv` | Derived pixel values.
| `datasets/csv/grid_statistics.csv` | Statistics per grid cell.
| `datasets/csv/timeseries.csv` | Daily area‑mean time‑series.
| `datasets/csv/annual-summary-statistics.csv` | Summary statistics per year.
| `datasets/geojson/study_area.geojson` | GeoJSON of the study area.
| `datasets/json/analysis_statistics.json` | Summary statistics of the analysis.
| `datasets/json/analysis_result.json` | Detailed analysis results.
| `datasets/json/final_answer.json` | Final answer JSON.
| `datasets/json/manifest.json` | Manifest of dataset files.
| `datasets/manifest.json` | Manifest of all repository files.

## Data structure
The primary data are in CSV and GeoJSON formats.  The time‑series CSV contains a daily mean precipitation value for the entire study area, with associated statistics (pixel count, stddev, min, max).  Grid statistics are provided per cell with latitude/longitude bounds and mean, min, max, and standard deviation.

## Usage
```python
import pandas as pd
# Load the daily time‑series
ts = pd.read_csv('datasets/csv/timeseries.csv')
# Compute the annual mean for 2023
annual_mean_2023 = ts[ts['timestamp'].str.startswith('2023')]['value'].mean()
print(f'Annual mean 2023: {annual_mean_2023:.3f} mm/day')
```

## Methodology and sources
The precipitation values are sourced from the CHIRPS daily precipitation product (UCSB‑CHG/CHIRPS/DAILY).  The study area is defined by a bounding box covering Nigeria (2.67° E – 14.68° E, 4.27° N – 13.89° N).  Statistics were computed using standard descriptive metrics (mean, median, std dev, min, max) over the time‑series and per‑grid‑cell.

## Limitations
The CHIRPS product is land‑only and does not include ocean pixels.  The dataset covers 2021‑2025; no observations for 2026 are available in the public catalog.

## Figures
![Map of study area](maps/map_study_area.png)
![Map of mean precipitation](maps/map_mean.png)
![Map of last year precipitation](maps/map_last_year.png)
![Time‑series chart](charts/chart_timeseries.png)
![Annual trend chart](charts/chart_annual_trend.png)
![Monthly climatology chart](charts/chart_monthly_climatology.png)
![Distribution chart](charts/chart_distribution.png)

---

<p align="center">Published by <a href="https://www.noraresearchlab.site">NORA Research Lab</a></p>
