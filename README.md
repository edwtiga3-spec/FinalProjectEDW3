# Forecasting Daily PM2.5 in Jakarta: A Comparison of Transfer Function, SETAR-Tree, and Hybrid Models

This repository contains the dataset, code, and output for our paper. We forecast the daily PM2.5 index at the DKI4 Lubang Buaya station, East Jakarta, 1, 7, and 30 days ahead with three models:

- **TF**: a transfer function model with other pollutants as inputs
- **SETAR-Tree**: a tree that splits the data by lag and threshold, with an autoregressive model in each leaf
- **Hybrid**: the TF forecast plus a SETAR-Tree forecast of the TF residuals

## Files

| File | Description |
| --- | --- |
| `Data_ISPU_DKI4_2024_2025.xlsx` | Dataset (700 days) |
| `pm25_final_paper.Rmd` | All code, from reading the data to the final tests |
| `pm25_final_paper.html` | Output of the `.Rmd` file: tables, figures, and test results |
| `README.md` | This file |

The explanations inside the `.Rmd` and `.html` files are written in Indonesian.

## Dataset

- **Source:** [Data Indeks Standar Pencemar Udara (ISPU) di Provinsi DKI Jakarta](https://satudata.jakarta.go.id/dataset/data-indeks-standar-pencemar-udara-ispu-di-provinsi-dki-jakarta), Satu Data Jakarta (Dinas Lingkungan Hidup)
- **Station:** DKI4 Lubang Buaya
- **Period:** January 1, 2024 to November 30, 2025, daily
- **Unit:** ISPU (Indonesian air pollutant standard index), not concentration

| Column | Description | Missing days |
| --- | --- | --- |
| `tgl` | Date | 0 |
| `tahun`, `bulan`, `tanggal` | Year, month, day | 0 |
| `stasiun` | Station name | 0 |
| `pm25` | PM2.5 index (output) | 18 |
| `so2` | SO2 index (candidate input) | 16 |
| `co` | CO index (candidate input) | 18 |
| `o3` | O3 index (candidate input) | 16 |
| `no2` | NO2 index (candidate input) | 17 |
| `pm10` | PM10 index (not used in the analysis) | 52 |

## How to run

There is only one code file, and it runs from top to bottom.

1. Install [R](https://cran.r-project.org/) and [RStudio](https://posit.co/download/rstudio-desktop/).

2. Download this repository (**Code > Download ZIP**) and extract it. Keep the `.Rmd` file and the `.xlsx` file in the same folder.

3. Install the packages in R (only once):

   ```r
   install.packages(c("readxl", "TSA", "forecast", "tseries", "rmarkdown", "knitr"))
   ```

   The `forecast` package must be version 8.17 or newer.

4. Open `pm25_final_paper.Rmd` in RStudio and click **Knit**. The result is saved as `pm25_final_paper.html` in the same folder.

   Without RStudio, run this in R from the same folder (requires [Pandoc](https://pandoc.org/installing.html)):

   ```r
   rmarkdown::render("pm25_final_paper.Rmd")
   ```

The run takes a few minutes at most. To see the results without running the code, download `pm25_final_paper.html` and open it in a browser, because GitHub shows only its source code.

## Order of the analysis

| Section in the `.Rmd` | Content |
| --- | --- |
| 1 | Read the data |
| 2 | Descriptive statistics and plots |
| 3 | Split into 560 in-sample and 140 out-of-sample days, then impute missing in-sample values |
| 4 | Box-Cox transformation |
| 5 | Stationarity tests (ADF and KPSS) |
| 6 | Transfer function: lag identification, estimation, and residual diagnostics |
| 7 | Teräsvirta nonlinearity test, lags 1 to 7 |
| 8 | SETAR-Tree: functions, hyperparameter tuning, and model for PM2.5 |
| 9 | Hybrid model: SETAR-Tree on the TF residuals |
| 10 | Rolling forecasts 1 to 30 days ahead |
| 11 | Forecast accuracy (RMSE, MAE, MAPE) and forecast plots |
| 12 | Diebold-Mariano tests with Holm correction |
| 13 | Conclusion |

Each section uses objects from the previous ones, so please run them in this order.

## Expected results

Use this table to check that the code ran correctly. It shows the out-of-sample RMSE (ISPU).

| Horizon | TF | SETAR-Tree | Hybrid | TF (observed inputs) | Hybrid (observed inputs) |
| --- | --- | --- | --- | --- | --- |
| 1 day | 12.55 | 12.69 | 12.64 | 10.15 | 10.26 |
| 7 days | 15.39 | 15.39 | 15.50 | 12.43 | 12.82 |
| 30 days | 22.28 | 18.60 | 22.24 | 17.12 | 17.08 |

The main results are the first three columns, where future values of SO2, CO, and O3 are also forecast. The last two columns use their actual values and serve only as a comparison, since these values are not known at the time of forecasting.

- With forecasted inputs, the accuracy of the three models does not differ significantly at any horizon.
- With observed inputs, TF and Hybrid are significantly more accurate than SETAR-Tree for 1 day ahead only.
- The hybrid model is not significantly more accurate than TF in any setting.

## Notes

- Only missing in-sample values are imputed (linear interpolation). Missing out-of-sample values are left as they are, and those days are not counted in the accuracy measures.
- The code uses no random numbers, so no seed is needed.
- The results above were checked with R 4.3.3, readxl 1.4.3, TSA 1.3.1, forecast 8.21.1, tseries 0.10-55, rmarkdown 2.25, and knitr 1.45. Other versions may give slightly different numbers.

## Authors

Ali Zainal Abidin, Firda Amallia Trisnawati, Aditya Wahib Erlangga, Naufal Mahdy Nashrullah, Rifi Aulia Rahman, Taufina Dhiya, and Roy Bintang Putra Widyatmoko

Department of Statistics, Institut Teknologi Sepuluh Nopember, Surabaya, Indonesia
