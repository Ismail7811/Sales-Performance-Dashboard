
# Sales Performance Dashboard | Power BI

An interactive Business Intelligence project built with Microsoft Power BI Desktop to analyze sales performance, product trends, profitability, and product returns using the Adventure Works sample dataset.

## Project Overview

This project transforms sales and returns data into an interactive dashboard designed to monitor business performance and explore the factors contributing to revenue and profitability.

The report brings together high-level KPIs, product rankings, category and subcategory analysis, geographical distribution, and return-rate information. Users can explore the results over time and across different countries.

## Dashboard Preview

![Sales Performance Dashboard](screenshots/dashboard.png)

The screenshot illustrates one report view. KPI values and rankings may change when report filters are applied.

## Key Performance Indicators

The dashboard highlights three main business indicators:

| KPI | Value shown in the dashboard preview |
|---|---:|
| Total Revenue | 24.91M |
| Total Orders | 25,164 |
| Total Profit | 10,457,715.43 |

The report also includes previous-month comparisons and target tracking for revenue, orders, and return rate.

## Business Questions

The dashboard helps explore questions such as:

- What is the overall revenue, order volume, and profit?
- How does recent monthly performance compare with its target?
- Which products generate the highest order volume?
- Which products generate the highest revenue?
- How are orders distributed across product categories and subcategories?
- Which products have higher return rates?
- How are sales distributed across countries?

## Dashboard Components

### 1. Sales Overview

- Total revenue, total orders, and total profit.
- Date range selection.
- Country filters.
- Previous-month indicators and target comparisons.
- Revenue target gauge.

### 2. Product Performance

- Product ranking by order volume.
- Top product by order volume.
- Top product by revenue.
- Product-level return-rate information.

### 3. Category and Subcategory Analysis

- Order distribution across product categories.
- Order distribution across product subcategories.
- Comparison of product groups.

### 4. Geographical Analysis

- Map showing sales distribution across geographical areas.
- Country selection to explore performance by market.

## Data Model

![Power BI Data Model](docs/Data_Model.png)

The Power BI model combines sales and returns information with customer, product, date, and geographical context.

The model contains the following tables:

| Table | Role in the analysis |
|---|---|
| `Sales` | Sales transactions, order dates, products, customers, and quantities. |
| `Returns` | Returned product quantities and return dates. |
| `Customers` | Customer attributes and segmentation information. |
| `Products` | Product details, costs, and selling prices. |
| `Product_Categories` | Product category information. |
| `Product_Subcategories` | Product subcategory information. |
| `Calendar` | Date dimension used for time-based analysis. |
| `Locales` | Geographical sales information, including country. |
| `Measure` | Dedicated table used to organize report measures. |
| `VIP CUSTOMER` | Calculated customer table included in the model. |

The product hierarchy is represented through product, subcategory, and category tables. Relationships connect the relevant tables to support analysis across the report.

## Data Sources

The project uses the CSV files stored in the `data/` directory:

| File | Description |
|---|---|
| `Sales.csv` | Sales transaction records. |
| `Returns.csv` | Product return records. |
| `Customers.csv` | Customer information. |
| `Products.csv` | Product information, including cost and price. |
| `Product_Categories.csv` | Product categories. |
| `Product_Subcategories.csv` | Product subcategories and their category keys. |
| `Calendar.csv` | Calendar dates. |
| `Locales.csv` | Country and sales-location information. |

The data is based on the Adventure Works sample business scenario and is intended for learning and portfolio demonstration.

## Tools and Technologies

| Technology | Use |
|---|---|
| Microsoft Power BI Desktop | Data modeling and interactive report development. |
| Power Query | Data import, preparation, and transformation. |
| DAX | Measures and calculated tables. |
| CSV | Source data format. |

## Repository Structure

```text
Sales-Performance-Dashboard/
│
├── data/
│   ├── Calendar.csv
│   ├── Customers.csv
│   ├── Locales.csv
│   ├── Products.csv
│   ├── Product_Categories.csv
│   ├── Product_Subcategories.csv
│   ├── Returns.csv
│   └── Sales.csv
│
├── docs/
│   └── Data_Model.png
│
├── powerbi/
│   └── MyProject.pbix
│
├── screenshots/
│   └── dashboard.png
│
├── .gitignore
└── README.md
```

## How to Open the Report

1. Install Microsoft Power BI Desktop.
2. Clone or download this repository.
3. Open `powerbi/MyProject.pbix` in Power BI Desktop.
4. If Power BI reports that a data source cannot be found, update the source paths to the CSV files in the repository's `data/` directory.
5. Refresh the data if necessary.

> **Note:** GitHub can display this README and the dashboard screenshots, but it cannot render a `.pbix` report as an interactive dashboard. Open the Power BI file in Power BI Desktop to interact with the report.

## Skills Demonstrated

- Business Intelligence and sales analysis.
- Data preparation and transformation with Power Query.
- Data modeling and table relationships.
- DAX measures and calculated tables.
- KPI monitoring and target comparison.
- Product and category performance analysis.
- Return-rate analysis.
- Geographical data visualization.
- Interactive dashboard design and data storytelling.

## Author

**Ismail Raguig**

Computer Engineering Student | Business Intelligence & Data Science

GitHub: [Ismail7811](https://github.com/Ismail7811)

Project: Sales Performance Dashboard – Power BI

## Acknowledgements

This is an educational portfolio project developed for learning and practicing Business Intelligence and Power BI. The data is based on the Adventure Works sample business scenario.

---

*Created for educational and portfolio purposes.*
