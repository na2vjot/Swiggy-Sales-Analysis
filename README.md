# 🍛 Swiggy Sales Analysis

An end-to-end data analysis project exploring Swiggy food order data across India — built using **Microsoft Excel** (Pivot Tables, Pivot Charts, and an interactive Dashboard).

---

## 📁 Project Structure

```
swiggy-sales-analysis/
│
├── data/
│   ├── Swiggy Raw Data Excel.xlsx        # Original raw dataset (197,430 rows)
│   └── Swiggy Sales Analysis.xlsx        # Cleaned data + Analysis + Dashboard
│
├── screenshots/
│   └── dashboard.png                     # Dashboard preview (add your screenshot here)
│
└── README.md
```

---

## 🎯 About the Dataset

The raw dataset contains **197,430 food orders** placed across India, with the following columns:

| Column | Description |
|--------|-------------|
| `State` | State where the order was placed |
| `City` | City where the order was placed |
| `Order Date` | Date the order was placed |
| `Day` | Day of week (derived) |
| `Quarter` | Quarter of the year (derived) |
| `Week` | Week number (derived) |
| `Restaurant Name` | Name of the restaurant |
| `Location` | Restaurant's locality |
| `Category` | Menu category (e.g., Snack, Recommended) |
| `Dish Name` | Name of the dish ordered |
| `Food Type` | Veg / Non-Veg (derived) |
| `Price (INR)` | Price of the dish in INR |
| `Rating` | Restaurant/dish rating |
| `Rating Count` | Number of ratings received |

---

## 📐 Key KPIs

| KPI | Value |
|-----|-------|
| **Total Sales** | ₹53,012,505.77 |
| **Total Orders** | 197,430 |
| **Average Rating** | 4.34 |
| **Average Order Value** | ₹268.51 |
| **Total Rating Count** | 5,591,574 |

---
## 📸 Dashboard Preview

![Swiggy Sales Analysis](dashboard/swiggy%20dashboard.png)

---

## 📊 Analysis Breakdown

### Monthly Sales Trend (Jan–Aug)

| Month | Sales (INR) |
|-------|-------------|
| Jan | 68,25,186.03 |
| Feb | 62,69,105.67 |
| Mar | 65,73,530.07 |
| Apr | 65,94,515.00 |
| May | 67,93,558.40 |
| Jun | 65,14,183.19 |
| Jul | 66,50,965.51 |
| Aug | 67,91,461.90 |

---

### Sales by Food Type

| Food Type | Sales (INR) | Share |
|-----------|-------------|-------|
| Veg | 3,41,80,397.94 | ~64.5% |
| Non-Veg | 1,88,32,107.83 | ~35.5% |

---

### Daily Sales Trend (by Day of Week)

| Day | Sales (INR) |
|-----|-------------|
| Sat | 77,82,935.40 |
| Thu | 76,64,619.49 |
| Sun | 76,38,004.02 |
| Fri | 75,79,992.78 |
| Wed | 75,42,103.06 |
| Mon | 74,45,437.01 |
| Tue | 73,59,414.01 |

---

### Quarterly Analysis

| Quarter | Sales (INR) | Avg Rating | Orders |
|---------|-------------|------------|--------|
| Q1 | 1,96,67,821.77 | 4.34 | 73,096 |
| Q2 | 1,99,02,256.59 | 4.34 | 74,163 |
| Q3 | 1,34,42,427.41 | 4.34 | 50,171 |

---

### Top 5 Cities by Sales

| City | Sales (INR) |
|------|-------------|
| Bengaluru | 54,56,798.41 |
| Lucknow | 31,17,359.65 |
| Hyderabad | 30,21,711.62 |
| Mumbai | 30,15,573.35 |
| New Delhi | 28,29,180.60 |

---

### State-wise Sales (Top 5)

| State | Sales (INR) |
|-------|-------------|
| Karnataka | 54,56,798.41 |
| Maharashtra | 30,15,573.35 |
| Telangana | 30,21,711.62 |
| Uttar Pradesh | 31,17,359.65 |
| Delhi | 28,29,180.60 |

*(Full state-wise breakdown for all 28 states/UTs is available in the `Analysis` sheet of the workbook.)*

---

## 🔍 Key Insights

- **Veg dominates:** Veg dishes account for roughly **65% of total sales**, nearly double that of Non-Veg.
- **Seasonal dip:** February shows the lowest monthly sales, while January and May lead.
- **Weekend strength:** Saturday is the highest-selling day, consistent with typical food-delivery weekend demand.
- **Steady ratings:** Average rating stays remarkably consistent (~4.34) across all quarters, indicating stable service/food quality.
- **Bengaluru leads:** Bengaluru is the single highest revenue-generating city, well ahead of Lucknow and Hyderabad.
- **Q3 slowdown:** Q3 sales and order volume drop noticeably compared to Q1 and Q2 (likely partial-quarter data, since the dataset only spans through August).

---

## 🛠️ Tools Used

- **Microsoft Excel** — Pivot Tables, Pivot Charts, Dashboard design

---

## 🚀 How to Use

1. Open `data/Swiggy Raw Data Excel.xlsx` to explore the original, unprocessed dataset.
2. Open `data/Swiggy Sales Analysis.xlsx` and navigate to:
   - **Swiggy Data** — cleaned dataset with derived columns (Day, Quarter, Week, Food Type)
   - **Analysis** — all pivot tables behind each KPI and chart
   - **Dashboard** — the final interactive visual dashboard
