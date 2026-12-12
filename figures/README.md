# 🖼️ Figures Guide

All figures below were extracted directly from the base64-encoded output cells
of the execution notebook `notebooks/london_air_pollution_dlnm.ipynb`.
They are reproducible by re-running the notebook.

| File | Cell | Description |
|---|---|---|
| `01_univariate_distributions.png` | Cell 24 | Histograms & KDE for daily mortality, temperature, ozone, humidity. |
| `02_correlation_heatmap.png` | Cell 26 | Pearson correlation matrix across all four daily variables. |
| `03_daily_time_series.png` | Cell 28 | Daily values + 30-day moving average time-series (2002–2006). |
| `04_monthly_seasonal_profiles.png` | Cell 30 | Monthly means showing annual seasonality in each variable. |
| `05_weekday_profiles.png` | Cell 32 | Mean and std across Monday through Sunday. |
| `06_annual_summary_trend.png` | Cell 34 | Yearly mean deaths and environmental exposures (2002–2006). |
| `07_baseline_spline_trend.png` | Cell 40 | Fitted natural cubic spline trend (`cr(time, df=35)`) on raw deaths. |
| `08_acf_pacf_residuals.png` | Cell 42 | ACF & PACF of Pearson residuals for baseline model (lags 1–30). |
| `09_temperature_mortality_curve_mmt.png` | Cell 51 | Exposure–response curve & Minimum Mortality Temperature (MMT ≈ 5.5 °C). |
| `10_dlnm_surface_and_contour_a.png` | Cell 61 | 3D surface plot of the bi-dimensional temperature–lag–mortality response. |
| `11_dlnm_surface_and_contour_b.png` | Cell 61 | 2D contour plot of the same DLNM prediction surface. |
| `13_seasonal_forest_plot.png` | Cell 77 | Forest plot comparing ozone Lag 1 RR: Cold (Oct–Apr) vs. Warm (May–Sep). |
| `14_sensitivity_forest_plot.png` | Cell 81 | Forest plot of 5 sensitivity specifications for warm-season ozone. |
| `15_warm_season_summary.png` | Cell 82 | Summary visualization of the warm-season quasi-Poisson GLM. |
