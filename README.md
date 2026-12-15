# Pharmacy Stock & Medicine Expiry Intelligence System

## Project Overview

The **Pharmacy Stock & Medicine Expiry Intelligence System** is an interactive Power BI dashboard developed to analyse pharmacy inventory, medicine expiry dates, sales performance and supplier purchasing activities.

The project aims to help pharmacy management monitor available stock, identify medicines approaching expiry, understand sales trends and evaluate purchasing patterns through interactive visualisations and business intelligence techniques.

## Project Objectives

- Monitor pharmacy inventory and available medicine stock.
- Identify expired medicines and batches approaching their expiry dates.
- Analyse medicine sales and revenue performance.
- Identify top-selling medicines and medicine demand patterns.
- Analyse supplier purchasing contributions.
- Monitor low-stock medicines using configurable reorder thresholds.
- Provide interactive dashboards to support data-driven decisions.

## Technologies Used

| Technology | Purpose |
|---|---|
| Power BI Desktop | Dashboard development and data visualisation |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and business KPIs |
| Data Modelling | Relationships between datasets |
| CSV | Dataset storage and input |

## Dataset Description

The project uses seven CSV datasets containing approximately **1.13 million records**.

| Dataset | Records | Description |
|---|---:|---|
| medicines.csv | 500 | Medicine information |
| categories.csv | 10 | Medicine category details |
| batches.csv | 35,477 | Batch, manufacturing and expiry details |
| sales.csv | 1,022,346 | Medicine sales transactions |
| purchases.csv | 80,363 | Medicine purchase transactions |
| suppliers.csv | 30 | Supplier information |
| branches.csv | 5 | Pharmacy branch information |

### Key Dataset Fields

- Medicine ID and medicine name
- Category and manufacturer
- Dosage form and strength
- Batch ID
- Manufacturing date and expiry date
- Purchase and sales dates
- Branch and supplier information
- Purchase quantity and sales quantity
- Selling price, purchase price and transaction amount

**Dataset note:** The supplied dataset contains sample transaction records dated from 2025 to 2026. It should be treated as demonstration data rather than live pharmacy operational data.

## Dashboard Pages

### 1. Inventory Overview

Provides an overall view of pharmacy inventory and sales performance.

**Key KPIs:**
- Total Medicines
- Total Current Stock
- Total Revenue
- Total Orders
- Expired Batches
- Expiring Within 30 Days

**Visualisations:**
- Top 10 Medicines by Units Sold
- Monthly Revenue Trend
- Current Stock by Category
- Inventory Distribution by Category
- Medicine Stock Details

### 2. Expiry & Risk Analysis

Focuses on medicine expiry monitoring and inventory risk identification.

**Key KPIs:**
- Expired Batches
- Expiring Within 30 Days
- Expiring Within 90 Days
- Batch Remaining Stock
- Expired Stock Quantity
- Expiry Risk Inventory Value

**Visualisations:**
- Batch Expiry Timeline
- Expiry Status Distribution
- Medicine Expiry Risk Details
- Batch Remaining Stock Analysis

**Expiry classifications:**
- Expired
- Critical
- Warning
- Safe
- Unknown

### 3. Sales & Demand Analysis

Analyses medicine sales performance and demand patterns.

**Key KPIs:**
- Total Revenue
- Total Units Sold
- Total Orders
- Revenue Growth

**Visualisations:**
- Top 10 Medicines
- Medicine Demand Matrix
- Branch Performance
- Monthly Revenue Trend
- Revenue by Category

### 4. Supplier & Reorder Analysis

Provides insights into supplier purchasing activities and stock replenishment requirements.

**Key KPIs:**
- Total Suppliers
- Total Purchase Value
- Total Purchase Quantity
- Low Stock Medicines

**Visualisations:**
- Supplier Purchase Contribution
- Purchase Value by Supplier
- Monthly Purchase Value
- Reorder Monitoring Table

## Key Features

- Interactive multi-page Power BI dashboard.
- KPI cards for business performance monitoring.
- Medicine expiry classification and risk monitoring.
- Current stock calculation using purchase and sales transactions.
- Top-selling medicine analysis.
- Monthly revenue and purchasing trends.
- Supplier contribution analysis.
- Configurable threshold-based reorder monitoring.
- Interactive branch, category, manufacturer and date slicers.
- Synchronized slicers across report pages.
- Page navigation for easier dashboard exploration.
- Medicine-level drill-through analysis.

## Data Modelling

The project uses a dimensional data model with separate dimension and fact tables.

**Dimension tables:**
- DimMedicine
- DimCategory
- DimBatch
- DimSupplier
- DimBranch
- DimDate

**Fact tables:**
- FactSales
- FactPurchases

The model connects the relevant dimensions to the sales and purchase transaction tables to support analytical reporting.

## DAX Concepts Used

The project applies DAX for business calculations and analytical measures, including:

- SUM()
- DISTINCTCOUNT()
- CALCULATE()
- FILTER()
- SUMX()
- SWITCH()
- IF()
- DIVIDE()
- TODAY()
- REMOVEFILTERS()
- USERELATIONSHIP()
- DATEADD()

These functions support revenue calculations, stock monitoring, expiry classification, purchasing analysis and time-based comparisons.

## Project Folder Structure

```text
Pharmacy-Intelligence-System/
│
├── Dashboard/
│   └── Pharmacy_Intelligence_System.pbix
│
├── Dataset/
│   ├── medicines.csv
│   ├── categories.csv
│   ├── batches.csv
│   ├── sales.csv
│   ├── purchases.csv
│   ├── suppliers.csv
│   └── branches.csv
│
├── Screenshots/
│   ├── inventory-overview.png
│   ├── expiry-risk-analysis.png
│   ├── sales-demand-analysis.png
│   └── supplier-reorder-analysis.png
│
├── image/
│   ├── header.png
│   ├── logo_1.png
│   ├── logo_2.png
├── README.md
└── .gitignore
```

## How to Use the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/Pharmacy-Intelligence-System.git
   ```

2. Open the project folder.

3. Navigate to the `Dashboard` folder.

4. Open `Pharmacy_Intelligence_System.pbix` using Power BI Desktop.

5. If Power BI requests the source CSV files, update the file paths to the corresponding files in the `Dataset` folder.

6. Refresh the data if required.

7. Explore the four dashboard pages using the navigation buttons and slicers.


## Business Assumptions and Limitations

- Reorder thresholds are configurable business assumptions; the dataset does not provide predefined reorder levels.
- Supplier delivery performance cannot be measured because delivery dates and lead-time information are not available.
- Customer segmentation is not included because customer identifiers are not provided.
- Expiry status uses the current date and is recalculated when the Power BI model refreshes.
- Current stock is calculated from purchase quantities minus sales quantities up to the current date.
- Expiry risk inventory value is an estimated purchase-cost exposure, not a confirmed financial loss.
- The dashboard is an analytical demonstration and is not connected to a live pharmacy management system.

## Dashboard Preview

### 1. Inventory Overview
<img width="1787" height="871" alt="Inventory Overview" src="https://github.com/user-attachments/assets/b71b990d-39ce-4596-b650-559fc96a022c" />

### 2. Expiry & Risk Analysis
<img width="1787" height="865" alt="Expiry Risk Analysis" src="https://github.com/user-attachments/assets/bf2d2caa-d677-47e2-b42a-2af51b4bf62f" />

### 3. Sales & Demand Analysis
<img width="1785" height="866" alt="Sales Demand Analysis" src="https://github.com/user-attachments/assets/69bcbf64-7f97-4ebb-876b-548f74686b14" />

### 4. Supplier & Reorder Analysis
<img width="1787" height="871" alt="Supplier Reorder Analysis" src="https://github.com/user-attachments/assets/23b759fc-3d21-4305-8c78-7b45162238be" />


### Model View
<img width="1778" height="872" alt="Screenshot 2026-12-15 191255" src="https://github.com/user-attachments/assets/eff4c6bb-74c7-468e-ad1d-2a7a18c914c1" />


## Future Enhancements

- Implement demand forecasting using machine learning.
- Develop intelligent medicine reorder recommendations.
- Add configurable safety stock and lead-time calculations.
- Integrate real-time pharmacy inventory data.
- Develop automated alerts for medicines approaching expiry.
- Integrate supplier delivery and performance analysis when suitable data becomes available.


## Project Category

Data Analytics | Business Intelligence | Power BI | Inventory Management | Pharmaceutical Analytics

---

If you find this project useful, feel free to explore the repository and share your feedback.
