# Egypt Telecommunications Sector Analysis (2002–2022) & 2023–2025 Forecast

![Power BI](https://img.shields.io/badge/Power%20BI-.pbip%20%7C%20TMDL%20%7C%2066%20DAX%20Measures-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.14%20%7C%20Pandas%20%7C%20Statsmodels-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Data](https://img.shields.io/badge/World%20Bank%20WDI-PA.NUS.FCRF%20%7C%20NY.GDP.MKTP.CD-0D9488?style=for-the-badge)
![Status](https://img.shields.io/badge/Audit-100%25%20Reconciled-0F2537?style=for-the-badge)

An end-to-end **economic time-series analysis, interactive Power BI dashboard, econometric forecasting suite, and executive presentation** examining Egypt's **Telecommunications sector** across **84 quarterly observations (2002-Q1 to 2022-Q4)** — converted to **current US$ million** using official **World Bank WDI (`PA.NUS.FCRF`)** period-average exchange rates and stress-tested against structural breaks, currency devaluations, and out-of-sample forecasting benchmarks.

---

## Key Highlights at a Glance

| Metric | Verified Value | Strategic Insight |
|---|---|---|
| **2002 → 2022 Output (EGP vs. US$)** | **29.3× EGP** (`7.1B → 207.5B`) vs. **6.9× US$** (`$1.57B → $10.83B`) | Nominal EGP overstates growth by **4.3×** due to FX depreciation (`4.50 → 19.16 EGP/$`) |
| **Overall CAGR (2002–2022, US$)** | **+10.13%** (raw) vs. **+5.11%** (excl. 2006 & 2012) | The 2006 structural break alone inflates full-period CAGR by **+4.54 pp** |
| **Best / Worst Year (YoY US$)** | **2006: +145.02%** (raw) / **2020: +23.58%** (clean) · **2017: −27.37%** | 2020 led organic growth (COVID digital boom); 2017 reflects Nov 2016 float lag (`USD/EGP +77.4%`) |
| **Private Sector Share** | **27.65% (2002) → 79.70% (2022)** | Locked at **80.10%** during 2012–2015 (fixed-ratio compilation flag) |
| **Per Capita & Bonus GDP Share** | **US$ 21.12 → US$ 97.55/person** (CAGR **+7.95%**) | Population (`+49.2%`) absorbs **2.18 pp/yr** · Share of Egypt GDP: **1.85% → 2.27%** (peak **3.74%**) |
| **Seasonality (Q1–Q4)** | Raw ANOVA `p = 0.931` → **Detrended `p = 0.0006`** | Secular growth masks a mild, significant **Q2 (`102.6`) & Q4 (`103.0`)** peak |
| **Linear Trend (`LINESTX`)** | Slope **+$22.17M/qtr** · Intercept **$489.18M** · **`R² = 0.698`** | Fixed for `QuarterDate` cross-filter context in Power BI DAX |
| **Best Forecast Model (Backtest)** | **FX-Aware EGP Trend: `5.78%` MAPE** (2020–22 holdout) | **4.4× more accurate** than unadjusted Holt-Winters ETS (`25.68%` MAPE) |
| **2025 Forecast Gap (ETS vs. FX-Adj)** | **$14.54B** (ETS) vs. **$7.59B** (Base FX-Adj) | **~$7.0B gap** driven by official 2023–2025 FX (`30.63 → 45.30 → 49.23 EGP/$`) |

---

## Visual Preview

### EGP vs. US$ Conversion: Removing the 4.3× Currency Illusion
![EGP vs USD Comparison](Telecom_Project_Output/charts/01_egp_vs_usd_comparison.png)

### Structural Break Distortion Test (2006 & 2012) & Sub-Period CAGRs
![CAGR and Structural Breaks](Telecom_Project_Output/charts/06_cagr_and_structural_breaks.png)

### Professional Forecast Fan (2023–2025): Official FX-Adjusted Scenarios vs. Unadjusted ETS
![Pro Forecast Scenarios](Telecom_Project_Output/charts/12_pro_forecast_scenarios_2023_2025.png)

### Out-of-Sample Model Backtest (Train: 2002–2019 · Holdout: 2020–2022)
![Model Backtest](Telecom_Project_Output/charts/13_forecast_model_backtest_2020_2022.png)

### Strategic Prioritization Matrix (Recommendations R1–R5)
![Strategic Prioritization Matrix](Telecom_Project_Output/charts/rec_03_impact_feasibility_matrix.png)

---

## Repository Structure

```text
.
├── README.md
├── Course Project Guidelines - Sector Analysis of Egypts Economy.pdf
├── Data for Egyptian Sectors (1).xlsx                  # Original raw dataset (read-only, untouched)
├── Egypt_Telecommunications_Sector_Analysis (2).pptx   # ★ Main Final Deck (25 slides: 20 main + 5 Appendix)
└── Telecom_Project_Output/
    ├── Telecom_Recommendations_Executive.pptx          # ★ Executive Recommendations Deck (12 slides)
    ├── Telecom_Pro_Forecast_2023_2025.pptx             # Standalone Pro Forecast & Backtest Deck (4 slides)
    ├── PowerBI_Project/                                # ★ Power BI Project (.pbip + TMDL + JSON Report)
    │   ├── Group#_Telecommunications.pbip
    │   ├── Group#_Telecommunications.SemanticModel/    # 8 TMDL tables, 66 DAX measures, star schema
    │   └── Group#_Telecommunications.Report/           # 6 pages + EgyptTelecomExecutive.json theme
    ├── charts/                                         # 16 publication-ready 300-DPI PNG charts
    ├── power_query_m_code.txt                          # Copy-paste-ready Power Query M scripts
    ├── dax_measures.dax                                # Full DAX library (7 Display Folders)
    ├── exchange_rates_2002_2022.csv                    # World Bank WDI PA.NUS.FCRF + regime notes
    ├── egypt_gdp_usd_2002_2022.csv                     # World Bank WDI NY.GDP.MKTP.CD (Task 6 Bonus)
    ├── telecom_cleaned_quarterly.csv                   # Audited 84-row quarterly dataset
    ├── telecom_annual_summary.csv                      # Annual KPI table (2002–2022)
    ├── forecast_scenarios_2023_2025.csv                # Quarterly multi-model & FX scenario dataset
    ├── cleaning_log.md                                 # 11-item data audit & checksum trail
    ├── analysis_summary.md                             # Verified statistical summary tables
    ├── forecast_pro_summary.md                         # Backtest accuracy & 2023–25 scenario tables
    ├── analysis_results.json                           # Machine-readable metrics (PPTX source of truth)
    ├── forecast_pro_results.json                       # Machine-readable forecast & backtest results
    ├── run_analysis.py                                 # Core Excel audit, stats & charts pipeline
    ├── run_forecast_pro.py                             # ETS/SARIMA/OLS backtest & FX fan generator
    ├── build_pbip.py                                   # Power BI .pbip generator
    ├── redesign_report_ui.py                           # Native Power BI theme & layout styler
    ├── build_pptx_v2_clean.py                          # Main 25-slide presentation builder
    ├── build_recommendations_pptx.py                   # 12-slide Recommendations deck builder
    └── build_forecast_pro_pptx.py                      # 4-slide Pro Forecast deck builder
```

*(Note: `Group#_Telecommunications.pptx`, `Group#_Telecommunications_Updated.pptx`, and `Egypt_Telecommunications_Sector_Analysis.pptx` are preserved earlier draft iterations; use **`Egypt_Telecommunications_Sector_Analysis (2).pptx`** and **`Telecom_Recommendations_Executive.pptx`** as the final submission decks.)*

---

## Power BI Dashboard Architecture

The `.pbip` project uses **TMDL** (`SemanticModel`) + **PBIR-Legacy JSON** (`Report`) with a clean star schema centered on `DimYear[Year]` (**8 tables · 66 DAX measures · 119 unique `lineageTag`s · 0 missing schema references**):

| Page | Purpose |
|---|---|
| `Home` | Custom HTML executive cover page with dynamic KPI cards (`2002–2022` cumulative/avg + `2022` context) |
| `1. Executive Overview` | Horizontal Tile `Series` slicer (`Total / Private / Public`), compact header `Year Range` slicer, EGP vs. US$ combo chart, official FX bar chart, and annual summary table |
| `2. Stats & Growth` | Best/Worst YoY, break-adjusted CAGRs, annual & quarterly series, YoY chart, and dual vertical **Matrix (`Show on rows`)** cards for descriptive stats & sub-period CAGRs |
| `3. Structure & Per Capita` | 100% stacked Public vs. Private share, dual-axis `US$/person` vs. `Population` combo chart, Total vs. Per Capita YoY %, and Bonus `% of Egypt GDP` area chart |
| `4. Seasonality & Forecast` | Q1–Q4 raw & detrended seasonality charts, quarterly actuals vs. **Amber dashed `LINESTX` trend line**, and single-series built-in ETS 12-quarter forecast (`95% CI`) |
| `5. Pro Forecast Scenarios` | Year tile slicer (`2023 | 2024 | 2025`), KPI cards from `07 - Pro Forecast`, multi-scenario line chart (`ETS Unadjusted` vs. `Bull / Base / Stress`), annual table with totals, and comparison bar chart |

### Opening in Power BI Desktop
1. Use **Power BI Desktop (2024 or newer)** with TMDL support enabled (*File → Options → Preview features*).
2. Open [`Telecom_Project_Output/PowerBI_Project/Group#_Telecommunications.pbip`](Telecom_Project_Output/PowerBI_Project/Group%23_Telecommunications.pbip).
3. If you clone this repository to a different folder path, update the **`FolderPath`** parameter under *Transform data → Edit parameters* to point to your local repo root (with a trailing backslash `\`).
4. Click **Refresh**, inspect all pages, and use **File → Save As → `.pbix`**.

---

## Multi-Model Forecast Backtest (2020–2022 Holdout, `n = 12`)

Trained strictly on **2002-Q1 to 2019-Q4 (`n = 72`)**, evaluated blind on **2020-Q1 to 2022-Q4 (`n = 12`)**:

| Model | RMSE (US$ M) | MAE (US$ M) | MAPE (%) | Mean Bias |
|---|---:|---:|---:|---:|
| **FX-Aware EGP Trend\*** | **$171.9M** | **$143.1M** | **5.78%** | **+$8.6M** |
| Naive OLS (`LINESTX`) | $366.7M | $295.2M | 11.49% | −$291.3M |
| SARIMA `(1,1,0)(1,0,0,4)` | $609.9M | $557.2M | 22.48% | −$557.2M |
| Holt-Winters ETS *(Power BI analog)* | $671.1M | $630.0M | 25.68% | −$630.0M |
| Damped ETS | $746.3M | $698.6M | 28.43% | −$698.6M |
| Break-Adjusted OLS | $811.8M | $779.2M | 32.04% | −$779.2M |

*\*Uses 2016–2019 EGP growth converted at realized 2020–2022 FX — demonstrating why emerging-market analysts should **forecast in local currency first, then apply explicit FX scenarios** rather than extrapolating USD series directly.*

### 2023–2025 Annual Forecast Summary (US$ Million)

| Year | Official WB FX (`EGP/$`) | ETS Unadjusted | **Bull** (`EGP +27.0%`) | **Base** (`EGP +21.7%`) | **Stress** (`EGP +10.3%`) | **FX Overstatement Gap** |
|---:|---:|---:|---:|---:|---:|---:|
| **2023** | `30.63` | $12,081.4M | $8,599.8M | **$8,241.0M** | $7,470.2M | **$3,840.5M** |
| **2024** | `45.30` | $13,312.6M | $7,381.6M | **$6,778.4M** | $5,569.7M | **$6,534.2M** |
| **2025** | `49.23` | $14,543.7M | $8,623.5M | **$7,588.5M** | $5,652.1M | **$6,955.3M** |
| **3-Yr Total** | — | **$39,937.7M** | **$24,604.8M** | **$22,607.9M** | **$18,692.1M** | **$17,329.9M** |

---

## Five Evidence-Based Recommendations

1. **R1 — Scale USD Digital & Outsourcing Exports** *(MCIT / ITIDA / Investors):* Build a natural FX hedge against devaluations like 2017 (`−27.4%` US$).
2. **R2 — FX-Indexed Tariffs & Smart Spectrum Terms** *(NTRA / Policymakers):* Align EGP retail pricing with USD capex realities alongside protected lifeline social bundles.
3. **R3 — Private Tower & Neutral-Host Fiber Sharing** *(4 MNOs & Infra Funds):* Cut duplicate passive capex by ~20–30% across an ~80%-private market.
4. **R4 — National-Accounts Data Transparency** *(MPED / CAPMAS):* Publish back-casted series, constant-price deflators, and metadata to eliminate undocumented breaks (`2006`, `2012`).
5. **R5 — Monetize Broadband via FinTech, Cloud & Rural Fiber** *(Telecom Operators):* Lift per capita output from `$97.55` (2022) toward `$120+` via mobile wallets, *Haya Karima* fiber bundles, and enterprise SaaS.

---

## Reproducing the Python Analysis

```bash
pip install openpyxl pandas numpy matplotlib seaborn scipy statsmodels python-pptx pillow
python Telecom_Project_Output/run_analysis.py
python Telecom_Project_Output/run_forecast_pro.py
python Telecom_Project_Output/build_pptx_v2_clean.py
python Telecom_Project_Output/build_recommendations_pptx.py
```

---

## Data Sources & Methodology Notes

- **Sector Output (2002–2022):** `Data for Egyptian Sectors (1).xlsx` — sheet `'Telecommunications '` (note trailing space; raw rows sorted Quarter-then-Year; 8 hardcoded `Total` cells verified in 2015–2016; `0` nulls, `0` arithmetic mismatches). Full audit in [`cleaning_log.md`](Telecom_Project_Output/cleaning_log.md).
- **Population (2002–2022):** `Population` sheet (source: [Macrotrends](https://www.macrotrends.net/global-metrics/countries/EGY/egypt/population)).
- **Official Exchange Rates (`PA.NUS.FCRF`):** [World Bank WDI](https://data.worldbank.org/indicator/PA.NUS.FCRF) / IMF IFS, period average EGP per 1 US$ (updated Dec 16, 2026). Annual average rates smooth float years (`2003`, `2016`, `2022`).
- **Egypt Total GDP (`NY.GDP.MKTP.CD`):** [World Bank WDI](https://data.worldbank.org/indicator/NY.GDP.MKTP.CD), current US$ (Task 6 Bonus benchmark).
- **Macroeconomic & Policy Citations:** Central Bank of Egypt (2022), IMF (2016, 2020, 2022), ITU (2010), MCIT (2022), MPED (2023), Scope Ratings (2023), U.S. International Trade Administration (2024), World Bank (2011).

> **Academic Integrity & AI Disclosure:** In accordance with course guidelines, AI tools assisted with drafting/debugging Power Query M-code, TMDL/DAX formulas (including `LINESTX`), Python visualization/backtest scripts, and slide layout/proofreading. All raw values, World Bank API series, cross-system reconciliations, and analytical conclusions were verified against primary sources.

---

## Team Credits

**Prepared By:**
- **Ahmed Naguib** — Data cleaning, Power Query, FX conversion & Audit Log
- **Abdullah Khairy** — Descriptive statistics, Growth, CAGRs, Structure, Per Capita & Bonus GDP
- **Anas Ramadan** — Seasonality, `LINESTX` trend, Pro Forecast & Backtest, Macro Drivers, Recommendations & Decks

**Supervised By:**
- **Dr. Mohamed Mehlawy**
