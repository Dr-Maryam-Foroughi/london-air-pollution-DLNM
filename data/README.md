# Data — London Air Pollution & Mortality, 2002–2006

This folder contains the daily time-series dataset used throughout the notebook
[`notebooks/london_air_pollution_dlnm.ipynb`](../notebooks/london_air_pollution_dlnm.ipynb)
(DLNM analysis of ozone, temperature, relative humidity and daily all-cause mortality in London).

## Files

| File | Format | Notes |
|------|--------|-------|
| `londondataset2002_2006.dta` | Stata (`.dta`, version 114/118-compatible) | Original source file, read with `pandas.read_stata`. Keeps Stata variable labels. |
| `londondataset2002_2006.csv` | Comma-separated UTF-8 (no BOM) | Exact export of the `.dta` file; identical rows and columns, dates as `YYYY-MM-DD`. |

Both files are byte-for-byte equivalent in content: **1,826 rows × 5 columns**.

## Dimensions

- **Rows:** 1,826 (one row per calendar day, continuous daily series)
- **Columns:** 5
- **Date range:** 2002-01-01 → 2006-12-31
- **Missing values:** 0 (all cells populated)
- **Duplicate dates:** 0
- **Calendar gaps:** 0 (every day in the range is present)

## Column descriptions

| # | Column | Type (Stata) | Type (pandas after load) | Unit | Description | Min | Median | Max |
|---|--------|--------------|--------------------------|------|-------------|-----|--------|-----|
| 1 | `date` | `%td` daily date | `datetime64[ns]` | calendar date | Day of observation (London, 2002-01-01 to 2006-12-31) | 2002-01-01 | 2004-07-01 | 2006-12-31 |
| 2 | `ozone` | `float` (Stata label: *Ozone level in ug/m3*) | `float32` | µg/m³ | Daily ambient ozone concentration | 1.182 | 34.922 | 119.246 |
| 3 | `temperature` | `float` (Stata label: *Temperature in deg C*) | `float32` | °C | Daily (mean) temperature | −1.401 | 11.473 | 28.175 |
| 4 | `relative_humidity` | `float` (Stata label: *Relative humidity in %*) | `float32` | % | Daily relative humidity | 31.225 | 69.612 | 98.863 |
| 5 | `numdeaths` | `int` (Stata label: *N deaths*) | `int16` | deaths/day | Daily count of all-cause deaths (outcome variable) | 99 | 148 | 280 |

Summary statistics (full sample, N = 1,826):

| Variable | Mean | Std. dev. | Q1 | Q3 |
|----------|------|-----------|----|----|
| `ozone` | 34.772 | 18.297 | 21.091 | 46.725 |
| `temperature` | 11.720 | 5.648 | 7.506 | 16.198 |
| `relative_humidity` | 69.101 | 13.698 | 58.694 | 80.362 |
| `numdeaths` | 149.509 | 20.703 | 135 | 162 |

> Note: the raw files contain only these five columns. All derived variables used in the
> notebook (`time`, `dow`, `month`, `season`, `ozone_lag1_per10`, `temp_lag0 … temp_lag21`,
> `temp_lag01_mean`, `temp_lag02_21_mean`, etc.) are created inside the notebook.

## How to load

### From a notebook / Python script (recommended, path-safe)

The loading cell of the notebook resolves the data relative to the `data/` folder and
works whether the notebook is started from the repository root or from `notebooks/`:

```python
from pathlib import Path
import pandas as pd

DATA_DIR = next(
    (p for p in [Path("data"), Path("../data"), Path.cwd() / "data"] if p.is_dir()),
    Path("data"),
)
dta_path = DATA_DIR / "londondataset2002_2006.dta"
csv_path = DATA_DIR / "londondataset2002_2006.csv"

if dta_path.exists():                 # preferred: keeps Stata labels / dtypes
    df = pd.read_stata(dta_path)
elif csv_path.exists():               # fallback: plain CSV
    df = pd.read_csv(csv_path, parse_dates=["date"])
else:
    raise FileNotFoundError(
        f"Dataset not found. Expected {dta_path} or {csv_path}."
    )

df["date"] = pd.to_datetime(df["date"]).dt.normalize()
df = df.sort_values("date").reset_index(drop=True)
df.head()
```

### Stata (`.dta`)

```python
import pandas as pd
df = pd.read_stata("data/londondataset2002_2006.dta")
```

In Stata itself:

```stata
use "data/londondataset2002_2006.dta", clear
describe
```

### CSV (`.csv`) — pandas

```python
import pandas as pd
df = pd.read_csv("data/londondataset2002_2006.csv", parse_dates=["date"])
```

### CSV — Excel

1. Open `londondataset2002_2006.csv` directly in Excel (File → Open), or
   Data → From Text/CSV → select the file → Delimiter: *Comma* → *Load*.
2. Column A (`date`) is imported as `YYYY-MM-DD`; format it as a Date if Excel shows text.
3. Column E (`numdeaths`) is an integer count; columns B–D are numeric exposures.

### CSV — R

```r
df <- read.csv("data/londondataset2002_2006.csv", stringsAsFactors = FALSE)
df$date <- as.Date(df$date)
```

## Reproducibility checks

```python
assert df.shape == (1826, 5)
assert list(df.columns) == ["date", "ozone", "temperature", "relative_humidity", "numdeaths"]
assert df["date"].is_monotonic_increasing and not df["date"].duplicated().any()
assert df.isna().sum().sum() == 0
```

## Source / citation

The dataset is the well-known "London 2002–2006" daily air-pollution and mortality series
used in distributed lag non-linear model (DLNM) tutorials (originally distributed with the
R `dlnm` package documentation). If you reuse it, cite the original source of the data and
the `dlnm` package.
