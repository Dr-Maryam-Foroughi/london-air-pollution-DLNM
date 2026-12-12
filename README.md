# 🌍 London Air Pollution & Daily Mortality: A Distributed Lag Non-Linear Model (DLNM) Study in Python

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Framework: statsmodels](https://img.shields.io/badge/statmodels-0.14+-294172.svg?)](https://www.statsmodels.org/)
[![DLNM: Python port of dlnm](https://img.shields.io/badge/DLNM-Python%20port-blueviolet)](#methodology)
[![Status: Complete](https://img.shields.io/badge/Status-Complete-brightgreen)](.)

A complete, end-to-end **environmental time-series epidemiology** workflow that implements **Distributed Lag Non-Linear Models (DLNM)** natively in **Python** — traditionally the preserve of the R `dlnm` package — to quantify the association between ambient air pollution (ozone and temperature) and daily all-cause mortality in **London (2002–2006)**.

The study explicitly handles **overdispersion** (Quasi-Poisson GLM), **seasonality and long-term trend** (natural cubic splines), **delayed effects** (lag structures up to 21 days), **seasonal effect modification** (warm vs. cold season), and formal **sensitivity analyses**.

---

## 📌 Research Questions

1. **Overall association:** Is ambient ozone (and temperature) associated with daily all-cause mortality in London across the full study period?
2. **Lag structure:** Are the effects immediate (lag 0), delayed (lag 1–21), or cumulative?
3. **Temperature–mortality shape:** What is the exposure–response curve and where is the Minimum Mortality Temperature (MMT)?
4. **Seasonal modification:** Does the ozone–mortality association differ between the **warm (May–Sep)** and **cold (Oct–Apr)** seasons?
5. **Robustness:** Do the findings survive changes to time-trend splines, temperature control, and cofactor adjustment?

---

## 🎯 Key Findings

| Question | Result |
|---|---|
| **All-year ozone effect (Lag 1)** | **RR = 1.0001** per 10 µg/m³ (95% CI: 0.9970–1.0031, p ≈ 0.97) — *not significant* |
| **Warm-season ozone effect (Lag 1)** | **RR = 1.0056** per 10 µg/m³ (95% CI: **1.0002–1.0111**, p = 0.043) → **+0.56% excess risk** |
| **Cold-season ozone effect (Lag 1)** | RR = 0.9982 (95% CI: 0.9946–1.0019, p = 0.34) — *not significant* |
| **Season × ozone interaction** | p = 0.711 (heterogeneity driven by seasonal composition, not a formal product-term interaction) |
| **Minimum Mortality Temperature (MMT)** | **≈ 5.5 °C** |
| **DLNM dispersion (φ)** | ≈ 1.13 → quasi-Poisson scale needed |
| **Robustness** | Warm-season effect stable across all 4 sensitivity specifications (max Δlog-RR ≈ 5.7%) |

> **Mechanism:** The significant **warm-season** effect is consistent with the **photochemical** nature of tropospheric ozone — elevated summer radiation and heat favour secondary oxidant formation and increase human outdoor exposure, while cold-season scavenging by NO and behavioural changes produce a "seasonal dilution" in unstratified analyses.

---

## 🔬 Methodology

The analysis pipeline (see `notebooks/london_air_pollution_dlnm.ipynb`) follows these stages:

1. **Data loading & validation** — `londondataset2002_2006.dta` (Stata), 1,826 calendar days (2002-01-01 → 2006-12-31), 0 missing days, 0 duplicates.
2. **Exploratory Data Analysis (EDA)** — univariate distributions, correlation heatmap, time-series decomposition, monthly seasonal profiles, weekday and annual summaries.
3. **Dispersion assessment** — variance-to-mean ratio to justify the **Quasi-Poisson** family.
4. **Baseline trend & seasonality modelling** — natural cubic spline `cr(time, df=35)` + weekday indicator, with QAIC-based model selection and ACF/PACF + Ljung–Box diagnostics.
5. **Temperature–mortality curve** — non-linear spline, MMT estimation, RR relative to MMT.
6. **Lag construction** — temperature lags 0–21, short-term (0–1) and delayed (2–21) moving averages.
7. **DLNM implementation** — bi-dimensional **cross-basis** function (see formulation below), fitted as a Quasi-Poisson GLM.
8. **Primary ozone models** — Lag 0, Lag 1, Lag 2, and Lag 0–1 mean comparisons.
9. **Seasonal stratification** — Warm (May–Sep, n=765) vs. Cold (Oct–Apr, n=1,040) models.
10. **Sensitivity analysis suite** — time-trend df (10/15/20), humidity adjustment, higher temperature df.

### 🧮 DLNM Formulation

A distributed lag non-linear model combines a **cross-basis** of a non-linear **exposure–response** dimension and a **lag–response** dimension:

$$\log[E(Y_t)] = \alpha + \text{ns}(time, df=35) + \beta^{\top} C(dow_t) + \sum_{j=0}^{21} f_{\text{lag}}(l) \cdot s(x_{t-l})$$

where for the temperature exposure:
- **Exposure–response basis:** natural cubic spline, `df = 4`
- **Lag–response basis:** natural cubic spline, `df = 3`, over lags **0–21 days**
- The full cross-basis matrix `cb_temp` is built via `dlnm.crossbasis`, yielding 12 basis columns fitted as a GLM.

Predictions are generated with `dlnm.crosspred`, **centred at the median temperature** (11.6 °C), producing the 3-D exposure–lag–response surface and contour plots.

### 🔻 Quasi-Poisson GLM

Daily mortality counts typically show **overdispersion** (φ = Var/Mean > 1). Standard Poisson regression would then underestimate standard errors and inflate Type-I error. All models therefore use the **quasi-Poisson** family with a free dispersion parameter (Pearson scale):

$$\operatorname{Var}(Y_t \mid \mathbf{x}_t) = \phi\,\mu_t, \qquad \log \mu_t = \mathbf{x}_t^{\top}\boldsymbol{\beta}$$

Estimated φ ≈ **1.13** (DLNM), confirming modest overdispersion and the need for scale-corrected standard errors (default `scale='X2'`).

### ❄️☀️ Seasonal Stratification Results

| Season | n (days) | Dispersion | **RR per 10 µg/m³ (95% CI)** | p-value |
|---|---|---|---|---|
| **Warm (May–Sep)** | 765 | 1.079 | **1.0056 (1.0002–1.0111)** | **0.043** |
| **Cold (Oct–Apr)** | 1,040 | 1.107 | 0.9982 (0.9946–1.0019) | 0.34 |

---

## 📂 Project Structure

```
repo_package/
├── data/
│   └── README.md                     # README about londondataset2002_2006.dta
├── notebooks/
│   └── london_air_pollution_dlnm.ipynb   # Full reproducible analysis
├── figures/
│   ├── README.md                     # Figure guide (extracted from notebook outputs)
│   ├── 01_univariate_distributions.png
│   ├── 02_correlation_heatmap.png
│   ├── 03_daily_time_series.png
│   ├── 04_monthly_seasonal_profiles.png
│   ├── 05_weekday_profiles.png
│   ├── 06_annual_summary_trend.png
│   ├── 07_baseline_spline_trend.png
│   ├── 08_acf_pacf_residuals.png
│   ├── 09_temperature_mortality_curve_mmt.png
│   ├── 10_dlnm_surface_and_contour_a.png
│   ├── 11_dlnm_surface_and_contour_b.png
│   ├── 13_seasonal_forest_plot.png
│   ├── 14_sensitivity_forest_plot.png
│   └── 15_warm_season_summary.png
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
├── linkedin_post_draft.md
└── github_repo_package.zip          # deliverable archive
```

---

## 🚀 Installation

```bash
# 1. Clone the repository
git clone https://github.com/Dr-Maryam-Foroughi/london-air-pollution-DLNM.git
cd london-air-pollution-dlnm

# 2. (Recommended) Create a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install --upgrade pip
pip install -r requirements.txt

# 4. Launch Jupyter and open the notebook
jupyter notebook notebooks/london_air_pollution_dlnm.ipynb
```

>  **Data Reference:** The dataset comprises daily time-series records of ambient ozone, temperature, relative humidity, and all-cause mortality in Greater London (2002–2006). This time series is widely used as a standard benchmark dataset in environmental epidemiology literature and DLNM tutorial applications.


---

## 👥 Citation

If you use this work, please cite:

```
London Air Pollution & Daily Mortality: A Distributed Lag Non-Linear
Model (DLNM) Study in Python.
© 2026 — MIT License.
Repository: london-air-pollution-dlnm
```

---

## 📄 License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for details. © 2026.

---

## ⚠️ Disclaimer

These are **model-based associations**, not causal effects. Results depend on model specification, choice of basis functions, lag window, and reference centering; interpret alongside confidence intervals and diagnostic checks.
