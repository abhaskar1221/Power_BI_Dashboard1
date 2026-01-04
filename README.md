# Procurement Spend & Supplier Analytics (Power BI)

## Overview

This project is an interactive **procurement analytics dashboard** built in **Power BI** to analyze spend drivers, supplier base structure, tail spend, and supplier-level performance. The report enables both **executive-level visibility** and **supplier-specific deep dives** through dynamic filtering and drill-through.

Key questions addressed include:

- How concentrated is spend across suppliers?
- Where does tail spend exist in the supplier base?
- Are spend increases driven by price or volume?
- Which suppliers warrant deeper operational or commercial review?

---

## Data Preparation & Feature Engineering

The analysis was built directly within Power BI using structured procurement tables, with feature engineering handled in the **data model and DAX layer**.

Key steps included:

- Working at the **invoice line item level** to maintain consistent analytical grain
- Creating derived attributes such as:
  - **Supplier spend bands** (e.g., `<$1K`, `$1K–$10K`, `$10K–$50K`, `$100K+`)
  - **Supplier-level total spend** for concentration and ranking analysis
  - **Monthly and yearly time attributes** for trend analysis
- Separating **local currency (LOC)** and **USD-converted amounts** to prevent mixed-currency aggregation issues

All calculations were implemented as reusable measures to ensure accuracy and flexibility across visuals.

---

## Data Modeling

The report uses a **STAR schema** optimized for procurement analytics:

- Central **Invoice Line Item** fact table
- Dimension tables for **Vendor**, **Item/Commodity**, **Category**, **Date**, and **Location**

Relationships were explicitly configured with correct **cardinality** and **cross-filter direction** to avoid ambiguity and double counting.

---

## DAX Measures & Best Practices

Measures were written using Power BI best practices, including:

- Explicit measures (no hidden implicit aggregations)
- Context-aware calculations using `CALCULATE`, `SUMX`, and `TOPN`
- Threshold-based logic for **tail spend identification**
- Correct **1-to-many cardinality** between fact and dimension tables
- Controlled **cross-filter direction** to prevent double counting
- Supplier-level measures calculated dynamically using filter context

Key metrics include:

- Total Spend (LOC & USD)
- Invoice Count
- Active Vendors
- Average Invoice Value
- Invoices per Supplier
- Top 10 Supplier Spend %
- Tail Supplier Count
- Supplier-level Savings

---

## Report Structure

### Spend & Price Overview

High-level analysis of spend trends, category mix, and price vs volume signals. 

Analyzes what is driving spend changes:
- Spend vs volume comparison
- Average unit price trends
- Category composition

Helps distinguish price-driven vs demand-driven spend increases.

![alt text](Images/Page1.png)

### Supplier Base Structure

Focused on supplier concentration and fragmentation, including:

- Top suppliers by spend
- Supplier distribution by spend band
- KPIs highlighting supplier density and tail spend

![alt text](Images/Page2.png)

### Supplier Deep Dive (Drill-Through)

Interactive drill-through page for individual suppliers showing:

- Supplier attributes and spend tier
- Realized savings
- Invoice volume over time
- Spend by commodity and category

This allows users to move from **portfolio-level insights** to **supplier-specific evaluation** in one click.

![alt text](Images/Page3.png)

---

## Visualizations & Interactivity

The dashboard uses a mix of visuals selected intentionally to support procurement analysis, including:

- **KPI cards** for executive-level indicators
- **Clustered column and bar charts** for supplier and category comparisons
- **Funnel and spend-band visuals** to highlight supplier base fragmentation and tail spend
- **Time-series charts** for spend and invoice trend analysis
- **Treemaps** for category and commodity spend composition
- **Drill-through pages** for contextual supplier-level analysis

All visuals support cross-filtering and interactive exploration.

---

## Power BI Skills Demonstrated

- STAR schema data modeling
- Relationship management (cardinality & cross-filter direction)
- Data cleaning and feature engineering within the model
- Advanced DAX for ranking, thresholds, and supplier analytics
- Interactive dashboard design and layout
- Use of buttons and slicers for navigation and drill-through
- Procurement-focused KPI design and storytelling
