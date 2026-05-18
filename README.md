# ecommerce-sales-dashboard
An interactive Excel dashboard analyzing global e-commerce performance, sales trends, and regional profitability using user-controlled form elements.

# E-Commerce Sales & Profitability Dashboard

## 📊 Project Overview
This project focuses on studying and analyzing the business performance of an E-commerce store with a vast network of global customers. Using historical sales data, I developed an interactive executive dashboard in Microsoft Excel to provide stakeholders with actionable, data-driven insights to optimize business performance, track monthly trends, and evaluate regional market shares.

The primary objective was to implement user-controlled filtering so stakeholders can seamlessly isolate trends and metrics across various product categories.

---

## 🛠️ Tech Stack & Tools
* **Software:** Microsoft Excel
* **Add-ins:** Data Analysis Add-In
* **Features Used:** Excel Form Controls (Combo Box Dropdown), Pivot Tables / Data Summary Tables, Dynamic Data Linking, and Advanced Data Visualization.

---

## 📈 Interactive Dashboard Preview
![E-Commerce Dashboard Preview](ecommerce-sales-dashboard.png)

---

## 🎯 Business Problem & Objectives
The management team required an intuitive analytical interface to track high-level performance metrics, understand product-level demand, and counter seasonal variability. 

Key objectives implemented:
1. **Dynamic Filtering:** Integrated a user-controlled combo box dropdown for Product Categories to filter all visual outputs dynamically.
2. **Temporal Trend Analysis:** Created a month-wise summary table and synchronized column chart tracking Sales vs. Profit margins.
3. **Geographical Performance:** Developed a region-wise performance table and distribution chart to easily surface dominant regional markets.
4. **Executive Key Metrics:** Built high-level visual callout cards displaying dynamically updating totals for Sales and Profit based on the active filter.

---

## 📂 Dataset Feature Breakdown
The underlying dataset (`E-Commerce Dashboard dataset.xlsx`) contains detailed transactional data with the following attributes:

| Feature Name | Description | Feature Name | Description |
| :--- | :--- | :--- | :--- |
| **Order ID** | Unique order ID of a product | **Discount** | Deduction from the usual cost |
| **Order Date** | Order placement date | **Profit** | Financial advantage or benefit |
| **Ship Date** | Shipment date of the placed order | **Shipping Cost**| Amount required to ship the order |
| **Aging** | Used to create a histogram bin | **Order Priority**| Precedence of the placed order |
| **Ship Mode** | Shipment mode of the placed order | **Customer ID** | Unique customer ID |
| **Product Category**| Product category classification | **Customer Name**| Name of the customer |
| **Product** | Name of the product | **City / State** | Location names |
| **Sales** | Sales revenue amount | **Country / Region**| Geographic market sectors |
| **Quantity** | Number of materials ordered | **Months** | The month the order was placed |

---

## ⚙️ Project Implementation Architecture

### 1. Data Preparation & Engineering
* Structured a dedicated processing layer (`Working_Sheet`) to isolate raw inputs from user-facing visuals.
* Built month-wise aggregated summaries tracking baseline financial metrics (Sales and Profit).
* Segmented spatial data into clear region-wise revenue distribution datasets.

### 2. User Control Interactivity
* Implemented a Form Control **Combo Box** populated with distinct product categories.
* Configured backend cell linking to capture live user interactions.
* Linked dependent summary tables using lookup logic to ensure charts update automatically upon user selection.

### 3. Dashboard Visualization Design
* **Sales & Profit by Month:** A dual-series column chart evaluating revenue performance against bottom-line margin trends throughout the calendar year.
* **Sales by Region:** A distribution chart organizing geographic performance to highlight market concentration.
* **KPI Callout Cards:** High-visibility text block structures tracking total value metrics ($) for the selected category.

---

## 🚀 How to Explore the Dashboard
1. Clone or download this repository to your local computer.
2. Open the file `E-Commerce Dashboard.xlsx` using a desktop version of **Microsoft Excel**.
3. Navigate to the main dashboard sheet.
4. Interact with the dropdown selector menu located at the top center of the dashboard to filter metrics instantly across different product segments.

---
*This project was completed as a Course-End Project for the Business Analytics with Excel Certification Training.*
