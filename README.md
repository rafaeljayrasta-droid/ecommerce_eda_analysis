# Exploratory Data Analysis: E-commerce Sales Dataset

## Project Description
This project is an Exploratory Data Analysis (EDA) of an e-commerce transaction dataset (`ecommerce.csv`). The goal is to answer business questions about sales performance — from the best-performing countries and products, to sales trends over time, to the busiest transaction hours — using data manipulation techniques with pandas and visualization with matplotlib/seaborn.

## Background
As a data analyst, I was asked to analyze e-commerce transaction data to uncover insights that could support business decision-making, such as which country is the main revenue contributor, which products sell the most, and when transactions peak during the day.

## Dataset
- **Source:** `ecommerce.csv`
- **Main columns:** `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`

## Feature Engineering
Several new columns were created to support the analysis:

| Column | Derived From | Reason |
|---|---|---|
| `Revenue` | `Quantity × UnitPrice` | `Quantity` and `UnitPrice` alone don't fully explain the actual total revenue per transaction |
| `Year`, `Month`, `Day` | `InvoiceDate` | Splitting the full date/time into separate components so the data can be grouped to observe trends over time |
| `Period` (YYYY-MM) | `Year` + `Month` | Combining year and month into a single column so the data can be grouped and sorted chronologically by month in one step |
| `Hour` | `InvoiceDate` | Identifying at which hour transactions occur most frequently during the day |

## Analysis Questions & Insights

**1. Top 10 countries by revenue?**

![Top 10 Countries by Revenue](images/top10_negara.png)

`United Kingdom` dominates revenue significantly, with a total of 93,011.36 — about 25.7 times higher than the second-ranked country, `Netherlands` (3,622.33). Even the combined revenue of the other 9 countries remains far below the UK's revenue alone, showing that the business relies heavily on the UK market as its primary contributor.

**2. Top 10 best-selling products?**

![Top 10 Best-Selling Products](images/Top10_Produk.png)

`WHITE HANGING HEART T-LIGHT HOLDER` (1,291 units) and `CREAM HEART CARD HOLDER` (1,032 units) are the two best-selling products, far ahead of the others, which range between 550–820 units. This gap shows that sales are concentrated in a small number of flagship products, so stock for the top 2 products should be prioritized, while lower-ranked products could be boosted through additional campaigns.

**3. Sales trend over time?**

![Monthly Sales Trend](images/Tren_Penjualan_Bulanan.png)

Sales peaked in November 2011 (~18,000), with an upward trend visible from August 2011 onward. The lowest point in December 2011 (~5,500) isn't a genuine decline — December 2011 data is only available up to the 9th, so revenue is automatically lower since the period doesn't cover a full month.

**4. Revenue of the top 10 countries by month?**

![Revenue of Top 10 Countries per Month](images/Revenue10_Negara_Teratas_perBulan.png)

`United Kingdom`'s revenue dominates far above the other 9 countries throughout the period — even at its lowest point (~4,700), it still remains well above the combined total of the other countries, which all stay within the 0–1,000 range. The UK trend rises from mid-2011, peaking in November 2011 (>16,000).

**5. What hour has the busiest transactions?**

![Number of Transactions per Hour](images/Jumlah_Transaksi_perjam.png)

Transactions start appearing from 7:00 AM, rising sharply toward a peak at 12:00 PM, then gradually declining until almost no transactions occur by 8:00 PM. Customer shopping activity is concentrated around midday (roughly 11:00 AM–3:00 PM), likely coinciding with lunch/break time.

## Multivariate Analysis: Correlation Heatmap

![Correlation Heatmap](images/Correlation_Heatmap.png)

The correlation between numerical columns (`Quantity`, `UnitPrice`, `Revenue`) shows that `Quantity` and `Revenue` have the strongest correlation (0.79), while `UnitPrice` to `Revenue` is relatively weak (0.09), and `UnitPrice` to `Quantity` is almost uncorrelated (-0.08). This indicates that revenue is driven more by the volume of items sold (quantity) than by unit price — a strategy of raising prices alone, without maintaining sales volume, is unlikely to have a major impact on revenue.

## Tools & Libraries
- Python
- pandas
- matplotlib
- seaborn
- Jupyter Notebook

## File Structure
```
├── ecommerce_eda_analysis.ipynb
├── README.md
├── ecommerce.csv
└── images/
    ├── top10_negara.png
    ├── top10_produk.png
    ├── tren_penjualan_bulanan.png
    ├── revenue_negara_per_bulan.png
    ├── transaksi_per_jam.png
    └── correlation_heatmap.png
```
