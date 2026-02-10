# 📂 Datasets Documentation

## 📌 Overview

This folder contains **all datasets used across the Month 3 – Data Science & Analysis Portfolio**.
The datasets represent **real-world and simulated data** from multiple domains including **Business, Healthcare, Sports, Finance, and E-commerce**.

All datasets are used strictly for **educational and analytical purposes**.


## 📊 Dataset Summary

| Project   | Domain            | Dataset Type              | Records (Approx.) |
| --------- | ----------------- | ------------------------- | ----------------- |
| Project 1 | Business / Retail | Sales Transactions        | 50,000+           |
| Project 2 | Healthcare        | Patient & Hospital Data   | 20,000+           |
| Project 3 | Sports            | Player & Match Statistics | 15,000+           |
| Project 4 | Finance           | Stock Market Data         | 10,000+           |
| Project 5 | E-commerce        | Customer & Order Data     | 30,000+           |


## 📁 Folder Structure

```bash
datasets/
│
├── project1_sales_data.csv
├── project2_healthcare_data.csv
├── project3_sports_data.csv
├── project4_financial_data.csv
├── project5_ecommerce_data.csv
└── README.md
```

(Some datasets may also be present inside individual project folders for project-specific usage.)


## 🏪 Project 1 – Sales / Business Dataset

**Description:**
Retail sales transaction data including customer purchases, product details, quantities, pricing, and order dates.

**Key Columns:**

* OrderID
* OrderDate
* CustomerID
* Product
* Category
* Sales
* Quantity
* Profit
* Region

**Usage:**

* Sales trend analysis
* Product performance evaluation
* Customer segmentation (RFM Analysis)


## 🏥 Project 2 – Healthcare Dataset

**Description:**
Hospital and patient-level data capturing treatment outcomes, costs, admissions, and satisfaction metrics.

**Key Columns:**

* PatientID
* Age
* Gender
* Department
* AdmissionDate
* TreatmentCost
* LengthOfStay
* SatisfactionScore

**Usage:**

* Patient statistics
* Treatment outcome analysis
* Operational efficiency insights

## ⚽ Project 3 – Sports Analytics Dataset

**Description:**
Sports performance data containing player statistics, team performance, and match-level information.

**Key Columns:**

* PlayerID
* Team
* MatchesPlayed
* Runs / Goals / Points
* Assists
* PerformanceRating

**Usage:**

* Player performance comparison
* Team analytics
* Match outcome patterns


## 📈 Project 4 – Financial Market Dataset

**Description:**
Stock market historical data including prices, volume, and returns.

**Key Columns:**

* Date
* StockSymbol
* Open
* High
* Low
* Close
* Volume

**Usage:**

* Stock trend analysis
* Risk & return evaluation
* Predictive modeling


## 🛒 Project 5 – E-commerce Dataset

**Description:**
E-commerce transaction and customer behavior data capturing purchases, frequency, and product demand.

**Key Columns:**

* CustomerID
* OrderID
* OrderDate
* ProductID
* Category
* PurchaseAmount
* PaymentMethod
* Location

**Usage:**

* Customer segmentation
* Purchase pattern analysis
* Recommendation insights



## 🧹 Data Cleaning Notes

Before analysis, datasets underwent:

* Missing value handling
* Data type corrections
* Duplicate removal
* Outlier treatment (where required)
* Date-time standardization

Detailed cleaning steps are documented in the `docs/data_cleaning_process.md` file.



## 📚 Data Sources

* Kaggle public datasets
* Open data repositories
* Simulated datasets created for analytical practice

⚠️ **Note:**
These datasets are **not used for commercial purposes** and are meant only for **learning, analysis, and portfolio demonstration**.


## ✅ Dataset Quality Checklist

✔ Clean and structured data
✔ Proper column naming
✔ Suitable for statistical analysis
✔ Ready for visualization & ML
✔ Documented usage
