# 🦟 Sri Lanka Dengue Surveillance Dashboard

An interactive epidemiological surveillance dashboard built with **Quarto**, **R**, and **Plotly** that visualises weekly dengue fever case data across all 25 districts of Sri Lanka. The dashboard covers national trends, seasonal patterns, district-level burden, anomaly detection, Rt estimation, and a 52-week ARIMA forecast.
link : https://dengue-surveillance.netlify.app/
---

## 📸 Dashboard Tabs

| Tab | What's inside |
|-----|--------------|
| 📊 **Overview** | KPI value boxes, weekly time series with anomaly flags and 4-week moving average, annual case totals bar chart, top-10 districts, seasonal heatmap |
| 📅 **Seasonality & Trends** | Epidemic curves overlaid by year, monthly profile (mean ± SD), monthly boxplots, STL decomposition (4 stacked panels), Rt estimation, year-over-year % change |
| 🗺️ **District Analysis** | District × year heatmap (top 14), top-8 annual trend lines, weekly sparklines, burden share pie chart, interactive Leaflet severity map with year selector |
| 🔎 **Data Explorer** | Filterable weekly records table, district summary statistics, district × year pivot table — all exportable to CSV/Excel |
| 🔮 **Forecasting** | ARIMA seasonal forecast (next 52 weeks) with 80% and 95% confidence bands, ACF plot, key-week forecast table |

---

## 📦 Requirements

### R packages

```r
install.packages(c(
  "denguedatahub",   # data source
  "tidyverse",
  "lubridate",
  "timetk",
  "anomalize",
  "tsibble",
  "plotly",
  "DT",
  "scales",
  "forecast",
  "EpiEstim",        # Rt estimation
  "leaflet",
  "sf",
  "geojsonio",
  "htmlwidgets",
  "htmltools",
  "zoo"              # rolling mean
))
```

### Quarto

Install Quarto CLI ≥ 1.4 from [quarto.org](https://quarto.org/docs/get-started/).

---

## 🚀 Getting Started

1. Clone the repository

```bash
git clone https://github.com/<your-username>/srilanka-dengue-dashboard.git
cd srilanka-dengue-dashboard
```

2. Install R packages listed above

3. Render the dashboard

```bash
quarto render dengue_dashboard_fixed.qmd
```

4. Open the generated `dengue_dashboard_fixed.html` in any modern browser — no server required.

---

## 📁 File Structure

```
.
├── dengue_dashboard_fixed.qmd   # Main Quarto dashboard source
├── custom.scss                  # Custom theme (maroon navbar, white background)
└── README.md
```

Both `dengue_dashboard_fixed.qmd` and `custom.scss` must be in the **same folder** before rendering.

---

## 📊 Data Source

Data comes from the [`denguedatahub`](https://github.com/thiyangt/denguedatahub) R package, which provides weekly district-level dengue case counts reported by the **Epidemiology Unit, Ministry of Health, Sri Lanka**.

```r
library(denguedatahub)
data(srilanka_weekly_data)
```

The dataset covers **25 districts** across multiple years of surveillance.

---

## 🔬 Methods

| Feature | Method |
|---------|--------|
| Anomaly detection | IQR method via `anomalize` + STL decomposition |
| 4-week moving average | `zoo::rollmean()` |
| Seasonal decomposition | `stats::stl()` with `s.window = "periodic"` |
| Rt estimation | Parametric serial interval via `EpiEstim` (mean SI = 15 days, SD = 9 days) |
| Forecast | Seasonal ARIMA via `forecast::auto.arima()`, 52-week horizon |
| Epidemic curves | Cases aggregated by epidemiological week, overlaid across years |
| Severity map | `leaflet` circle markers sized and coloured by annual case count, with per-year radio toggle |

---

## 🎨 Theme

The dashboard uses a custom SCSS theme (`custom.scss`) built on top of Quarto's **cosmo** Bootstrap base:

- Navbar — solid maroon `#800000` with white text
- Tab bar — teal accent `#117A8B`
- Page background — white
- Card headers — red bottom border accent
- Inter font (Google Fonts)

---

## 📄 License

This project is released under the [MIT License](LICENSE). The underlying dengue data is publicly reported surveillance data from the Sri Lanka Ministry of Health.

---

## 🙏 Acknowledgements

- [`denguedatahub`](https://github.com/thiyangt/denguedatahub) by Thiyanga S. Talagala for curating and packaging the Sri Lanka dengue surveillance data.
- [Epidemiology Unit, Ministry of Health, Sri Lanka](http://www.epid.gov.lk) for the original data.
- [Quarto](https://quarto.org) for the dashboard framework.
