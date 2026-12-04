# Winter Air Pollution in Yerevan — is it the weather, or is it us?

Every winter the air in Yerevan turns unhealthy, and the usual explanation is
geography: the city lies in a basin, and in the cold months a temperature
inversion puts a lid of still air over it. If that is the whole story, there is
little the city can do.

This project tests that explanation on three winters of hourly measurements
from a citizen sensor network, combined with hourly reanalysis weather.

**The answer: both, but not in the same way. Weather decides *which days* are
bad. People decide that there is anything to trap.**

📄 **[Read the report](report.pdf)** · 📊 [Source](report.Rmd)

A group project for **DS116 Data Visualization**, American University of
Armenia, autumn 2026, by **Vahan Tonoyan, Arsen Kocharyan and Nare Davtyan**.

---

## What we found

| | |
|---|---|
| **69%** of winter days exceed the WHO 24-hour guideline | against 0% in the warm season |
| **48%** of the day-to-day variation within winter is explained by dispersion | so the official explanation is half right |
| **5 vs 27 µg/m³** under the same low boundary layer, warm season vs winter | the other half |
| **×1.9 emissions × ×2.3 weather** | how winter reaches 4.3 times the warm season |
| **+16% per day** on still days, **−18%** on windy ones | pollution accumulates over days |
| **2% of homes, 98% of heating particles** | firewood, from published fuel and emission data |

![PM2.5 against boundary layer height, winter and warm season](figures/same-weather.png)

In the warm season the line is flat: a low lid over a city that is not emitting
traps nothing. In winter the same lid gives roughly five times more.

---

## Reproducing the report

`report.pdf` is the knitted output of `report.Rmd`. Knitting the source
regenerates the submitted PDF exactly: every number in the text is computed by
inline R code, so nothing can drift out of date.

```r
install.packages(c("tidyverse", "lubridate", "patchwork", "broom",
                   "sandwich", "lmtest", "scales", "knitr", "rmarkdown"))

rmarkdown::render("report.Rmd")   # or click Knit in RStudio
```

The report is a LaTeX PDF, so a TeX distribution is required. If you do not
have one:

```r
install.packages("tinytex")
tinytex::install_tinytex()
```

All thresholds — minimum readings per hour, minimum hours per day, the WHO
guideline, which months count as winter — are defined once in the `settings`
chunk at the top of the report. Changing one of them updates the text, every
figure and the robustness table together.

---

## Repository layout

```
├── report.Rmd      the analysis and the report; knits to report.pdf
├── report.pdf      the submitted report
├── render.R        one-line wrapper around rmarkdown::render()
├── data/
│   ├── yerevan_pm_hourly_sensorcommunity_full.csv      164,176 sensor-hours
│   ├── yerevan_pm_sensors_full.csv                     sensor models and coordinates
│   ├── yerevan_weather_hourly_openmeteo_2023_2026.csv  28,824 hours of weather
│   ├── armenia_household_gas_monthly_2020.csv          published figures, sourced per row
│   └── yerevan_heating_fuels.csv                       published figures, sourced per row
└── figures/        charts exported for this README
```

---

## Data and method

| Source | What it gives | Period |
|---|---|---|
| [Sensor.community](https://sensor.community/) | Hourly PM2.5 and PM10 from citizen sensors in Yerevan | Jul 2023 – Oct 2026 |
| [Open-Meteo](https://open-meteo.com/) (ERA5 reanalysis) | Hourly temperature, wind, humidity, precipitation, boundary layer height | Jul 2023 – Oct 2026 |
| R2E2, *Analysis of Options for Sustainable Heating in Armenia* (2022) | Heating fuels of Yerevan households (ILCS 2020); monthly household gas use | 2020 |
| German national emission inventory (2025) | PM2.5 emitted per unit of heat, by fuel | 2025 |

Eight sensors are used. One was excluded for being in Gyumri, 100 km away, and
one for being a different model with no winter data that reads three times its
neighbours. Both exclusions are stated in the report.

The analysis takes the median across sensors as the hourly city value, keeps
days with at least 18 valid hours, models `log(PM2.5)` on dispersion variables
with Newey–West standard errors, and then separates emissions from dispersion
by fitting each season's response to weather and exchanging the weather between
them. Every headline number is recomputed five ways in the robustness table.

## Honest limits

- Citizen sensors are not reference monitors. The argument rests on
  *comparisons*, where a constant calibration offset largely cancels, and the
  eight devices correlate at 0.88–0.99.
- Weather comes from a reanalysis grid cell, not a station.
- We never measured a source. The conclusion about firewood rests on published
  survey and emission-factor data, and is an indication rather than a
  measurement.
- Three winters is three observations. We do not claim a trend.

## Licence

Code and text: [MIT](LICENSE). Data files are redistributed for reproducibility
and remain under their original terms: Sensor.community under its open data
licence, and Open-Meteo / ERA5 (Copernicus) for non-commercial use with
attribution. The two published-figure tables carry their source in every row.
