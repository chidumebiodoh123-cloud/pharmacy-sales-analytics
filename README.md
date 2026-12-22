# Pharmacy Sales Data Analysis (MySQL & Power BI)

**Business Question:** Which products, dosage forms, and customers drive pharmacy revenue and gross profit, how do sales and prescription volumes fluctuate across months and hours of the day, and where are margins eroding?

---

## Executive Summary

Analysing **918,353 historical records** across four relational pharmacy tables (`det_sales`, `ms_product`, `ms_sales`, and `transaction`), total sales reached **14.66 billion** against **10.99 billion** in purchase cost, yielding **3.67 billion** in gross profit at an overall **25.04% gross profit margin** across **4.05M units sold** and **124,942 unique prescriptions**.

Revenue is concentrated in high-value specialty drugs and a single institutional buyer: **Herceptin 440 mg/20** generated the highest revenue (**1.15B**) and gross profit (**314.17M**), whereas **Metformin 500 mg** led unit volume (**140,891 units**). **Tablets** and **vials** together account for **65.9%** of total revenue, while **Customer `001`** contributed **5.98B (40.78%)** across **38,150 prescriptions**. Monthly revenue peaked in **September 2015 (~1.65B)** while prescription volume peaked in **October 2015 (11,719 prescriptions)**; meanwhile, the `gram` product unit recorded a **3.37M gross loss**, flagging pricing and cost-capture issues for review.

---

## Data Source & Scope

- **Database:** `db_pharmacy` (imported from raw SQL dump into MySQL Server 8.4)
- **Coverage:** Jan – Dec 2015 historical pharmacy transactions
- **Tools Used:** MySQL Server 8.4 / MySQL Workbench (cleaning, validation, EDA), Power Query (CSV ingestion & typing), Power BI Desktop (star-schema data model, DAX measures, 4-page interactive report)

| Table | Role | Cleaned Records |
|---|---|---:|
| `det_sales` | Primary sales-detail fact table (grain for revenue, cost, margin, units) | 398,596 |
| `transaction` | Transaction ledger (decoupled from `det_sales` in BI to avoid double-counting) | 387,054 |
| `ms_sales` | Prescription header table (date, time, customer, doctor, status, compounding) | 126,747 |
| `ms_product` | Product master (product ID, name, selling unit/type, manufacturer, RSP) | 5,956 |
| **Total** | | **918,353** |

---

## Data Cleaning & Modeling Decisions

1. **Schema Standardization:** Translated source Indonesian field names into clear analytical columns (`KD_OBAT` → `product_id`, `NAMA` → `name`, `SAT_JUAL` → `type`, `HNA` → `purchase_price`, `HJ` → `selling_price`).
2. **Text & Type Hygiene:** Trimmed whitespace, standardized inconsistent selling-unit labels, and retained all identifiers (`product_id`, `customer_id`, `doctor_id`, `prescription_no`) as **text** in Power BI so leading zeros (such as Customer `001`) are preserved.
3. **Invalid Record Handling:** Removed duplicate rows and zero/negative quantity entries; retained verified zero-price records present in the source system and flagged them as a caveat for operational follow-up.
4. **Referential Integrity & Model Grain:** Verified **zero unmatched product keys** when joining `det_sales` and `transaction` to `ms_product`. Configured one-to-many single-direction relationships from `ms_product` and `ms_sales` to both detail tables with **no direct join between `det_sales` and `transaction`**, preventing fan-out double-counting.
5. **Cross-Tool Validation:** Because direct MySQL-to-Power BI connection hit an internal driver error (Error State 18), cleaned CSVs were exported from MySQL into Power BI and every headline DAX measure (`Total Revenue`, `Total Cost`, `Gross Profit`, `Gross Profit Margin`, `Total Units Sold`, `Total Prescriptions`) was reconciled against the MySQL query outputs.

---

## Headline KPIs (MySQL & Power BI Reconciled)

| Metric | MySQL | Power BI (DAX) |
|---|---:|---:|
| Total Revenue | 14,663,106,566.46 | 14,663,106,566.46 |
| Total Cost | 10,991,122,265.85 | 10,991,122,265.85 |
| Gross Profit | 3,671,984,300.61 | 3,671,984,300.61 |
| Gross Profit Margin | 25.04% | 25.04% |
| Total Units Sold | 4,054,070.31 | 4,054,070.31 |
| Total Prescriptions | 124,942 | 124,942 |

---

## Key Analytical Findings

1. **Revenue vs. Volume Leaders Diverge:** **Herceptin 440 mg/20** leads revenue (**1.15B**) and gross profit (**314.17M**), whereas **Metformin 500 mg** drives the highest unit volume (**140,891 units**)—requiring separate stock strategies for high-margin biologics vs. high-velocity chronic generics.
2. **Dosage Form Concentration:** **Tablets (5.48B)** and **vials (4.17B)** account for **65.9%** of total revenue (**781** and **130** products respectively).
3. **Heavy Customer Concentration:** **Customer `001`** accounts for **40.78%** of total revenue (**5.98B** across **38,150 prescriptions**) out of ~56K total customers.
4. **Seasonality & Intraday Patterns:** Revenue peaked in **September 2015 (~1.65B)** while prescriptions peaked in **October 2015 (11,719)**; January recorded the lowest monthly revenue (**649.6M**).
5. **Margin Leakage:** The `gram` product unit logged an aggregate gross loss (**~3.37M**), and **Neurodex FC komb** posted the lowest margin (**23.02%**) among the top 20 high-volume products.

---

## Power BI Dashboard

Four interactive dashboard pages (`Pharm sales Dashboard.pbix`):

| Executive Overview | Product Performance |
|---|---|
| ![Executive Overview](screenshots/executive_overview.png) | ![Product Performance](screenshots/product_performance.png) |

| Sales Trends | Customer Analysis |
|---|---|
| ![Sales Trends](screenshots/sales_trends.png) | ![Customer Analysis](screenshots/customer_analysis.png) |

---

## Recommendations

1. **Protect High-Contribution & High-Velocity Stock:** Maintain strict reorder and expiry controls on top revenue biologics (**Herceptin 440 mg/20**) alongside high-volume staples (**Metformin 500 mg**).
2. **Audit Loss-Making & Low-Margin Lines:** Investigate purchase vs. selling price records for `gram`-unit items (gross loss of ~3.37M) and review supplier/discount terms on **Neurodex FC komb** (23.02% margin).
3. **Mitigate Single-Customer Dependency:** Track **Customer `001`** retention closely while expanding mid-tier clinic/institutional accounts to reduce concentration below 40.8%.
4. **Align Staffing & Procurement to Demand Windows:** Use monthly peaks (Sep–Oct), weekday patterns, and hourly traffic curves from Page 3 to schedule dispensing staff and supplier deliveries.

---

## Limitations

- Historical 2015 dataset without operating overhead, dispensing labour, or inventory holding costs—so figures represent **gross profit**, not net operating profit.
- Zero-price lines retained from source records require operational verification before pricing changes.
- Raw SQL dump (`>70 MB`) is excluded from GitHub; cleaned CSVs (`data/cleaned/`) and the compiled `.pbix` report are included.

---

## Repository Structure

```text
├── data/cleaned/                                 # Cleaned CSV tables exported from MySQL
│   ├── det_sales.csv
│   ├── ms_product.csv
│   ├── ms_sales.csv
│   └── transaction.csv
├── docs/
│   └── Pharm sales data analysis documentation.docx
├── screenshots/                                  # Exported 4-page Power BI report visuals
│   ├── executive_overview.png
│   ├── product_performance.png
│   ├── sales_trends.png
│   └── customer_analysis.png
├── Pharm sales Dashboard.pbix                    # Complete Power BI Desktop workbook
└── README.md
```
