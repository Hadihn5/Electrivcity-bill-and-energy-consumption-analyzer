<div align="center">

# ⚡ Electricity Bills & Energy Consumption Analyzer

### 📊 An interactive Excel dashboard for West Bengal households


<img width="350" height="220" alt="ask your dashboard" src="https://github.com/user-attachments/assets/e404cf58-411b-40ec-bb94-55b439d31d5c" />
<img width="1000" height="700" alt="Dshboard" src="https://github.com/user-attachments/assets/ccea0357-0cbd-41a8-b50a-14750123d3de" />
<img width="1770" height="456" alt="Forecast" src="https://github.com/user-attachments/assets/883bb588-5d6e-4a78-a4af-ccc39135b9cc" />
<img width="1037" height="156" alt="Predicted tariff" src="https://github.com/user-attachments/assets/8f52e8fa-320e-45a5-bb32-7f32c4e58a2d" />






[🎯 Findings](#-key-findings) · [✨ Features](#-features) · [🚀 Get Started](#-get-started) · [⚠️ Limitations](#%EF%B8%8F-limitations)

</div>




## 📖 About

This dashboard analyses household electricity use and bills across **West Bengal** 🇮🇳, comparing **CESC** and **WBSEDCL**.

- 🏠 1,000 households, 📍 23 districts
- 📅 Apr 2025 to Mar 2026, plus a 🔮 forecast to Jun 2026
- 💰 All amounts in ₹ INR

### 🖼️ Dashboard Preview

![Executive Dashboard](docs/dashboard.jpeg)

---

## 🎯 Key Findings

| | Metric | Value |
|---|---|---|
| 💰 | Total billed | ₹11,20,511.60 |
| 🧾 | Average bill per customer | ₹1,120.51 |
| ⚡ | Total units consumed | 173,960 kWh |
| 🏠 | Avg. units per household per month | 173.96 kWh |
| ❄️ | AC penetration | 18.7% |
| 🔥 | Usage with AC vs without | 379.2 vs 126.8 kWh (**+252.4 kWh**) |
| 📈 | High consumers (>300 kWh) | 16.3% |
| 🔌 | WBSEDCL / CESC customer share | 85.7% / 14.3% |
| 🏙️ | Kolkata households | 51 |
| 🔮 | April 2026 forecast | ~163.9 kWh per household |

> 💡 **Takeaway:** an air conditioner roughly triples a household's monthly usage, and monthly averages are flat to slightly falling (about -1.65 kWh per month).

---

## ✨ Features

<details>
<summary><b>📊 Executive Dashboard</b> (click to expand)</summary>

- KPI cards for billing, consumption, AC usage and customers
- 7 charts: units by district, share of units, average bill and units, usage bands, revenue share, top 5 districts, forecast
- 🎛️ **Slicers** for district and provider

</details>

<details>
<summary><b>🔮 Forecast</b></summary>

- 3-month projection with Excel's `FORECAST.ETS` (exponential smoothing)
- 95% confidence bounds and a trend-slope check

![Monthly consumption and forecast chart](docs/forecast-chart.png)

📋 **Forecast table** (Apr 2026 to Jun 2026 highlighted in green):

![Electricity Units Forecast table](docs/forecast-table.png)

</details>

<details>
<summary><b>💲 Predicted Tariff Rates</b></summary>

Slab-based tariff inputs used to model bills for each provider (fixed charge, fuel surcharge, duty and tier rates).

![Predicted tariff rates](docs/predicted-tariff.png)

| | ⚡ WBSEDCL | 🏙️ CESC |
|---|---|---|
| Fixed charge | ₹25 | ₹30 |
| Surcharge per unit | ₹0.35 | ₹0.40 |
| Duty | 4.7% | 4.7% |
| Tier 1 / Tier 2 rate | ₹5 / ₹6 | ₹5.5 / ₹6.5 |
| Rate for 300 to 500 units | ₹7 | ₹7.5 |
| Rate above 500 units | ₹7.5 | ₹8 |

> ⚠️ These are modelling assumptions, not official tariffs (see Limitations).

</details>

<details>
<summary><b>💬 Ask Dashboard</b></summary>

Type a question like *"What is the AC penetration rate?"* and get an answer.

> 🤖 This is keyword matching built with `IF`/`SEARCH` formulas, **not** an AI model. It supports about a dozen question types listed on the tab.

</details>

<details>
<summary><b>🗂️ Workbook sheets</b></summary>

| Sheet | What it holds |
|---|---|
| 📊 `Executive Dashboard` | KPIs, charts, Q&A |
| 🧾 `Electricity Bill` | One bill per household with charge breakdown |
| 👤 `Customer Master` | District, urban/rural, household size, provider |
| 🔌 `Appliance Consumption` | Appliance wattage, hours and monthly kWh |
| 💲 `Tariff Reference` | Editable slab rates and charges |
| 🏙️ `District Summary` | Per-district averages and appliance ownership |
| 🔮 `Forecast` | Monthly history, forecast, confidence bounds |
| 💲 `Predict_tariff_rate` | Provider tariff parameters for bill prediction |
| 🧮 `merged_energy_consumption_data` | Combined data and KPI formulas |
| 📌 Pivot sheets | Feed the dashboard charts |
| 💬 `Ask Dashboard` | Question-answer logic |

</details>

---

## 🚀 Get Started

1. ⬇️ Download `Electricity_Dasboard.xlsx`
2. 📂 Open it in **Microsoft Excel 365 / 2021+** (desktop)
3. 🖱️ Go to **Executive Dashboard** and click the slicers to filter
4. ✏️ Want to experiment? Edit the yellow cells on **Tariff Reference** and the bills recalculate

> 🚫 Google Sheets and LibreOffice don't fully support the slicers and forecast functions used here.

---

## ⚠️ Limitations

<details>
<summary><b>Click to read before using the numbers</b></summary>

- 💲 **Tariff rates are placeholders**, not verified against CESC, WBSEDCL or WBERC orders. Bills and revenue are modelled, not official.
- 🧾 Each household has **one bill**, so monthly trends compare different households, not the same ones over time.
- 📉 The forecast uses only 12 data points, so the confidence range is wide.

</details>

---

## 🛠️ Built With

📗 Microsoft Excel: pivot tables · slicers · charts · `FORECAST.ETS` · nested formulas

## 👤 Author

**MD Hadi Naiyer**

<!-- Add a LICENSE and a data source line before publishing. -->
