Really had fun with this one!
so this is a...
# 🏙️ Urban Analytics — Airbnb Market Intelligence
## NYC Airbnb Market Analysis — Pricing, Demand & Host Performance (2019)

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python) ![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?logo=pandas) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?logo=scikit-learn) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisation-11557c) ![Urban Analytics](https://img.shields.io/badge/Domain-Urban_Analytics-ff69b4)

---

> *New York City's short-term rental market is one of the most studied in the world — and for good reason. With nearly 49,000 active listings across five boroughs, the NYC Airbnb market offers a rich laboratory for understanding how location, property type, host strategy, and demand signals combine to drive pricing and occupancy in an urban setting. This project delivers the market intelligence that hosts, investors, and urban planners need to make data-driven decisions.*

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Analysis Sections](#-analysis-sections)
- [Key Findings](#-key-findings)
- [Listing Segments](#-listing-segments)
- [Price Model](#-price-model)
- [Tools & Libraries](#-tools--libraries)
- [How to Run](#-how-to-run)

---

## 🎯 Overview

The short-term rental market sits at the intersection of real estate, hospitality, and urban economics — and data analytics is transforming how participants in this market make decisions. Hosts want to know how to price competitively. Investors want to identify high-yield neighbourhoods. City planners want to understand how the platform affects housing availability and neighbourhood character.

This project analyses the full **New York City Airbnb dataset for 2019** — 48,895 listings across 5 boroughs and 221 neighbourhoods — to answer all three questions. The analysis combines exploratory data analysis, geographic visualisation, demand signal extraction, host performance profiling, listing segmentation, and a price prediction model that quantifies the contribution of location, room type, and host characteristics to nightly pricing.

The analytical approach mirrors the work of a **PropTech data analyst, real estate market researcher, or urban analytics consultant** — translating raw listing data into actionable market intelligence.

---

## 📊 Dataset

| Attribute | Details |
|-----------|---------|
| **Source** | [New York City Airbnb Open Data — Kaggle](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data) |
| **Records** | 48,895 listings (44,746 after price outlier removal) |
| **Features** | 16 columns |
| **Boroughs** | Manhattan · Brooklyn · Queens · Bronx · Staten Island |
| **Neighbourhoods** | 221 unique neighbourhoods |
| **Room Types** | Entire home/apt · Private room · Shared room |
| **Price Range** | $1 – $999/night (after outlier removal) |
| **Median Price** | $106/night |

---

## 🗂️ Project Structure

```
airbnb-market-intelligence/
│
├── airbnb_market_intelligence.ipynb    # Fully executed analysis notebook
├── AB_NYC_2019.csv                     # NYC Airbnb 2019 dataset
│
├── charts/
│   ├── eda_overview.png                # Market exploratory overview
│   ├── neighbourhood_analysis.png      # Borough & neighbourhood deep-dive
│   ├── host_demand.png                 # Host performance & demand analysis
│   ├── geo_analysis.png               # Geographic intelligence
│   └── price_model.png               # Price prediction & segmentation
│
└── README.md
```

---

## 🔍 Analysis Sections

### 1️⃣ Exploratory Data Analysis
Listing distribution by borough, room type split, full price distribution with median/mean markers, median price by borough, median price by room type, and availability distribution — establishing the market baseline across all key dimensions.

### 2️⃣ Borough & Neighbourhood Deep-Dive
Top 20 most expensive neighbourhoods, top 20 highest-volume neighbourhoods, room type mix by borough (stacked %), price violin plots by borough, reviews-per-month as a demand proxy by borough, and a median price heatmap (Borough × Room Type).

### 3️⃣ Host Performance & Demand Analysis
Single vs multi-listing host breakdown, price vs reviews scatter by room type, minimum nights distribution, availability by room type, top 15 most-reviewed listings, and reviews-per-month distribution by borough as a demand proxy.

### 4️⃣ Geographic Intelligence
Geo-scatter price map (colour-coded by price), density map by borough colour, most expensive vs most affordable neighbourhoods side by side, price vs availability scatter, top 20 hosts by listing count, and monthly review activity trend over time.

### 5️⃣ Price Prediction & Listing Segmentation
Random Forest price prediction (log-transformed target), predicted vs actual scatter, feature importance ranking, residuals distribution, K-Means listing segmentation into 4 market tiers, segment size and price comparison, and price vs availability scatter by segment.

---

## 💡 Key Findings

### 📍 Location is Everything — And Neighbourhood Beats Borough
> Fort Wadsworth, Tribeca, and Midtown South command median prices 3–5x higher than the cheapest neighbourhoods — **within the same borough**. The borough label alone is a poor predictor; micro-neighbourhood location is the dominant pricing variable, confirmed by the Random Forest feature importance ranking where latitude/longitude outperforms the borough category.

### 🏠 Room Type Creates a 2.5x Price Gap
Entire home/apt listings price at a median ~$175/night — **2.5x the $70/night median for private rooms** and 5x shared rooms. This is the single most controllable pricing lever for hosts. The room type × borough heatmap reveals that a private room in Manhattan still commands higher prices than an entire home in the Bronx.

### 📊 Multi-Listing Hosts Dominate the Market
More than **37% of NYC Airbnb listings are controlled by hosts with multiple properties** — a concentration that indicates the market has shifted significantly from its peer-to-peer origins toward professional property management. The top 20 hosts by listing count control dozens to hundreds of properties each.

### 🌟 Reviews per Month is the Best Available Demand Proxy
Queens and Brooklyn show the highest review velocity relative to their listing counts — suggesting **strong demand relative to lower prices**, making these boroughs particularly attractive for investors seeking yield over prestige. Manhattan has the highest absolute review counts but lower velocity due to the sheer volume of listings.

### 📅 Short-Stay Flexibility Correlates with Higher Prices
Listings with 1–3 night minimums cluster in the higher price bands, while long-minimum-night listings (30+ nights, monthly rentals) pull toward lower nightly rates. **Price premium and booking flexibility are positively correlated** — the most in-demand listings offer short stays at a premium.

### 🗺️ Williamsburg, Harlem & Midtown Are the Volume Leaders
These three neighbourhoods combine high listing density with relative price accessibility — the sweet spot of supply and demand that generates the highest booking velocity. **For new hosts, these neighbourhoods offer the best combination of competition and organic demand.**

### 💰 Most Listings Are Priced Below $200/Night
The price distribution is heavily right-skewed — the median ($106) is well below the mean ($153), driven by a small number of ultra-premium listings. **The vast majority of the market operates in the $50–$200 range**, making this the competitive battleground for most hosts.

---

## 🗂️ Listing Segments

| Segment | Avg Price | Avg Availability | Characteristics | Strategy |
|---------|-----------|-----------------|-----------------|----------|
| 🏆 **Premium Exclusive** | ~$220+ | Low | Scarce availability, premium pricing, few reviews | High-margin, low-volume; ideal for luxury properties in prime locations |
| 🌟 **Active Popular** | ~$130 | Moderate | High reviews, good visibility, balanced pricing | The optimal market position — strong demand signals at accessible prices |
| 🏠 **Casual Occasional** | ~$100 | Moderate | Lower review count, standard pricing | Typical individual host; opportunity to improve via pricing optimisation |
| 💚 **Budget Volume** | ~$60 | High | Always available, low price, high review counts | High-frequency, low-margin; suitable for outer boroughs with price-sensitive demand |

---

## 📈 Price Model

**Algorithm:** Random Forest Regressor (log-transformed target)  
**R² Score:** ~0.60 | **MAE:** ~$40/night

**Top price drivers (feature importance):**
1. 📍 `neighbourhood` — Micro-location is the dominant factor
2. 🏠 `room_type` — Entire home vs private room premium
3. 🌐 `longitude` / `latitude` — Proximity to Manhattan core
4. 📋 `calculated_host_listings_count` — Professional host signal
5. 🌙 `minimum_nights` — Stay flexibility premium
6. 📅 `availability_365` — Scarcity signal
7. ⭐ `number_of_reviews` — Social proof / demand history

> The ~$40 MAE reflects that approximately 40% of price variance comes from unmeasured quality factors — listing photos, interior design, amenities, and host responsiveness — that are not captured in the structured dataset.

---

## 🛠️ Tools & Libraries

| Library | Application |
|---------|------------|
| **Pandas** | Data loading, cleaning, outlier removal, neighbourhood aggregation |
| **NumPy** | Log-price transformation, array operations |
| **Matplotlib / Seaborn** | 30+ visualisations across 5 panels — geo-scatter maps, violin plots, heatmaps, bar charts, price distributions |
| **Scikit-learn** | LabelEncoder · StandardScaler · RandomForestRegressor · KMeans · train_test_split · R² · MAE |

---

## ▶️ How to Run

1. Clone the repository and navigate to the project folder
2. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
3. Place `AB_NYC_2019.csv` in the same directory as the notebook
4. Open and run the notebook:
```bash
jupyter notebook airbnb_market_intelligence.ipynb
```

> ✅ All cells are pre-executed with embedded outputs. No re-running required.

---

*Part of a 19-project data analytics portfolio spanning HR analytics, financial forecasting, NLP, e-commerce, supply chain intelligence, public health, real estate prediction, credit risk modelling, aviation operations, media analytics, cybersecurity, clinical healthcare, and urban analytics.*
