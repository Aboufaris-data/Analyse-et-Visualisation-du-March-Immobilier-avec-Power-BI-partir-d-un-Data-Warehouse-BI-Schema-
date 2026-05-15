# 🏠 Avito Vue Globale — Power BI Dashboard

> An interactive Power BI report analyzing the Moroccan real estate market based on Avito listings, covering price segmentation, city distribution, and geographic intelligence.

---

## 📊 Dashboard Overview

The report is composed of **3 interactive pages**, each addressing a different analytical angle:

### 1. Vue Globale du Marché (Market Overview)
![Dashboard 1](DASHBOARD_SCREENSHOTS/dashboard_1.png)

- **KPIs:** Total number of listings, number of cities, average market price
- **Bar chart:** Distribution of listings by city (Casablanca, Tanger, Rabat, etc.)
- **Donut chart:** Price category segmentation (High / Medium / Low)
- **Filters:** Price category, city, and surface area range

---

### 2. Analyse des Prix & Tendances (Price & Trend Analysis)
![Dashboard 2](DASHBOARD_SCREENSHOTS/dashboard_2.png)

- **KPIs:** Average price (2.40M MAD), average surface area (179.70 m²)
- **Scatter plot:** Price vs. Surface area, color-coded by city
- **Bar chart:** Average price per city (ranked)
- **Donut chart:** Average price by category
- **Filters:** City, price category, and surface range

---

### 3. Intelligence Géographique Immobilière (Geographic Real Estate Intelligence)
![Dashboard 3](DASHBOARD_SCREENSHOTS/dashboard_3.png)

- **Bar chart:** Average price per city (top cities: Rabat, Tanger, Temara…)
- **Map visual:** Geographic price distribution across Morocco (bubble map)
- **Filters:** City, price category, surface range

---

## 🗂️ File Structure

```
📁 Avito_PowerBI_Project/
├── 📁 DASHBOARD_SCREENSHOTS/
│   ├── 🖼️ dashboard_1.png         # Screenshot – Market Overview
│   ├── 🖼️ dashboard_2.png         # Screenshot – Price & Trend Analysis
│   └── 🖼️ dashboard_3.png         # Screenshot – Geographic Intelligence
├── 📁 POWER_BI/
│   └── 📄 Avito_Vue_Global.pbix   # Main Power BI report file
└── 📄 README.md                   # Project documentation
```

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|------|-------|
| **Power BI Desktop** | Report building & visualization |
| **DAX** | Calculated measures (average price, KPIs) |
| **Power Query** | Data cleaning & transformation |
| **Bing Maps / OpenStreetMap** | Geographic map visual |
| **Avito.ma** | Data source (Moroccan real estate listings) |

---

## 📐 Key Metrics (Default View)

| Metric | Value |
|--------|-------|
| Total Listings | 54 |
| Number of Cities | 34 |
| Average Market Price | 2.49M MAD |
| Average Surface Area | 179.70 m² |
| Dominant Price Category | Medium (92.59%) |

---

## 🔍 Features

- ✅ Cross-filtering across all visuals on every page
- ✅ Slicers for **city**, **price category**, and **surface area** range
- ✅ Dynamic KPI cards that respond to active filters
- ✅ Geographic bubble map showing price distribution by region
- ✅ Price segmentation logic (High / Medium / Low) via DAX

---

## 🚀 Getting Started

1. **Clone or download** this repository
2. Open `Avito_Vue_Global.pbix` in **Power BI Desktop** (version 2.x or later)
3. If prompted, refresh the data source connection
4. Use the slicers on the left panel to filter by city, price category, or surface area
5. Navigate between the 3 report pages using the tabs at the bottom

> ⚠️ Power BI Desktop is required to open `.pbix` files. Download it free from [Microsoft](https://powerbi.microsoft.com/desktop/).

---

## 📌 Notes

- All prices are in **Moroccan Dirhams (MAD)**
- Surface area is in **m²**
- Data was scraped from **Avito.ma** and may reflect a snapshot in time
- The geographic map visual requires an internet connection to render

---

## 👤 Author

Made with ❤️ using Power BI  
Feel free to fork, star ⭐, or open an issue if you have suggestions!