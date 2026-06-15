# 🦠 COVID-19 Global Case Analysis

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![REST API](https://img.shields.io/badge/REST%20API-disease.sh-00C7B7)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Charts-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?logo=googlecolab)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> Time-series analysis of global COVID-19 data fetched live via REST API — covering case trends, country comparisons, mortality rates, India deep-dive, and a 30-day forecast.

---

## 📌 Project Overview

This project uses **live data fetched via the disease.sh REST API** (no API key required) to analyze the spread and impact of COVID-19 across 180+ countries.

Key questions answered:
- How did global COVID-19 cases and deaths evolve over time?
- Which countries were hit the hardest by cases and mortality?
- How did India's pandemic timeline look compared to the world?
- Which countries had the highest mortality rate?
- What does a simple near-future trend forecast look like?

This project demonstrates a real-world **Data Analyst + API integration workflow** — live data fetching, JSON parsing, time-series analysis, and forecasting basics.

---

## 🌐 Data Source — REST API

| Detail | Info |
|--------|------|
| API | [disease.sh](https://disease.sh) — Open Disease Data |
| Key Required | ❌ No — completely free |
| Data Source | Johns Hopkins CSSE |
| Update Frequency | Every 10 minutes |
| Format | JSON |

### API Endpoints Used

| Endpoint | Data Fetched |
|----------|-------------|
| `/v3/covid-19/all` | Live global summary |
| `/v3/covid-19/countries` | All countries current data |
| `/v3/covid-19/historical/all?lastdays=all` | Global daily timeline |
| `/v3/covid-19/historical/India?lastdays=all` | India daily timeline |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.8+ | Core language |
| Requests | HTTP API calls |
| Pandas | JSON → DataFrame, time-series processing |
| NumPy | Numerical operations, forecasting |
| Matplotlib | Time-series charts, scatter plots |
| Seaborn | Country comparison bar charts, heatmaps |
| Google Colab | Development environment |

---

## 📊 Visualizations (10 Charts)

| # | Chart | Type | Insight |
|---|-------|------|---------|
| 1 | Global Daily New Cases Over Time | Bar + Line | Multiple COVID waves visible |
| 2 | Global Daily Deaths Over Time | Bar + Line | Deaths peaked after cases (hospital lag) |
| 3 | Top 10 Countries by Total Cases | Horizontal Bar | USA leads globally |
| 4 | Top 10 Countries by Total Deaths | Horizontal Bar | USA and Brazil most affected |
| 5 | Top 10 Countries by Mortality Rate | Horizontal Bar | Small countries can have high rates |
| 6 | Cases Per Million Population | Horizontal Bar | Fairer country comparison |
| 7 | India — Daily Cases & Deaths | Dual Chart | 2nd wave (Apr–May 2021) is clearly visible |
| 8 | Cases vs Deaths Scatter | Scatter | Strong positive correlation |
| 9 | Active vs Recovered vs Deaths | Pie | Majority of cases recovered |
| 10 | 30-Day Linear Forecast | Line + Confidence Band | Trend direction prediction |

---

## 🔬 Key Concepts Demonstrated

### Time-Series Analysis
```python
# 7-day rolling average to smooth reporting gaps
df_global['cases_7day_avg'] = df_global['new_cases'].rolling(7).mean()
```

### API Data Fetching
```python
response = requests.get("https://disease.sh/v3/covid-19/all")
data = response.json()  # nested JSON → parsed into DataFrame
```

### Deriving Daily New Cases from Cumulative Data
```python
df['new_cases'] = df['total_cases'].diff().fillna(0).clip(lower=0)
```

### Mortality Rate Calculation
```python
df['mortality_rate'] = (df['deaths'] / df['cases'] * 100).round(2)
```

### Linear Trend Forecast
```python
coeffs = np.polyfit(x, y, deg=1)
forecast = np.poly1d(coeffs)(future_days)
```

---

## 🔍 Key Findings

- 🌍 Global COVID-19 cases exceeded **700 million** with over **6 million deaths**
- 📈 The world experienced **4 major waves** — visible clearly in the time-series charts
- 🇺🇸 **USA** recorded the highest total cases and deaths globally
- 💉 Global mortality rate stands at approximately **1–2%**
- 🇮🇳 **India's 2nd wave (April–May 2021)** was the deadliest period with record daily deaths
- ⚖️ Cases per million is a fairer metric — small countries often rank higher than large ones
- 📉 Deaths lagged behind case peaks by approximately **2–3 weeks** (hospital pressure lag)

---

## 🚀 How to Run

### Google Colab (Recommended — No Setup Needed)
1. Open [Google Colab](https://colab.research.google.com)
2. Upload `covid_api_colab.py`
3. Run all cells — data fetches **live from API automatically**
4. No dataset download needed ✅

### Local
```bash
# Clone the repo
git clone https://github.com/your-username/covid19-case-analysis
cd covid19-case-analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn requests

# Run
python covid_api_colab.py
```

---

## 📁 Project Structure

```
covid19-case-analysis/
│
├── covid_api_colab.py       # Main analysis code (Colab-ready, API-based)
├── plots/                   # Generated chart images
│   ├── 01_global_cases.png
│   ├── 02_global_deaths.png
│   ├── 03_top10_cases.png
│   ├── 04_top10_deaths.png
│   ├── 05_mortality_rate.png
│   ├── 06_cases_per_million.png
│   ├── 07_india_deepdive.png
│   ├── 08_cases_vs_deaths_scatter.png
│   ├── 09_global_pie.png
│   └── 10_forecast.png
└── README.md
```

---

## 💡 Skills Demonstrated

- ✅ REST API integration using `requests` library
- ✅ JSON parsing and nested data extraction
- ✅ Time-series data processing
- ✅ Rolling averages for trend smoothing
- ✅ Cumulative to daily conversion using `.diff()`
- ✅ Country-level comparison and filtering
- ✅ Mortality rate and cases-per-million calculations
- ✅ Multi-panel chart creation with `plt.subplots()`
- ✅ Basic linear trend forecasting with `numpy.polyfit`
- ✅ Business insight generation from public health data

---

## ⚠️ Note on Forecast

The 30-day forecast uses a **simple linear trend** for educational purposes. Real-world epidemic forecasting uses advanced models like:
- ARIMA (AutoRegressive Integrated Moving Average)
- Facebook Prophet
- LSTM (Long Short-Term Memory Neural Networks)

---

## 🎓 Internship Context

This project was completed as part of the **Data Science Internship at Skillinfytech IT Solutions**.

---

## 👩‍💻 Author

**Priyadharshini**
B.Tech — Artificial Intelligence & Data Science
Velalar College of Engineering and Technology, Erode

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/your-username)
