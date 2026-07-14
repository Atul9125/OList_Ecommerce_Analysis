# 🛒 Olist E-Commerce Analytics Dashboard

An end-to-end data analytics project on the **Olist Brazilian E-Commerce dataset** — covering database design (PostgreSQL), data quality auditing, SQL-based business analysis, and an interactive **Power BI dashboard**.

![SQL](https://img.shields.io/badge/SQL-PostgreSQL-336791?logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/status-completed-brightgreen)

---

## 📌 Project Overview

Olist is a Brazilian e-commerce marketplace that connects small businesses to customers. This project analyzes real, anonymized order data (2016–2018) to answer key business questions around **sales performance, delivery logistics, customer behavior, and seller/product performance.**

The project follows a complete analytics workflow:

1. **Data Modeling** – Designed a normalized relational schema (star-schema style) in PostgreSQL.
2. **Data Loading & Validation** – Imported all 9 raw CSV files and ran data quality checks (nulls, orphan records, negative values, impossible dates).
3. **SQL Analysis** – Wrote 15+ analytical queries covering revenue, growth, delivery performance, and customer value.
4. **Dashboard** – Built an interactive Power BI dashboard (`DASBOARD_OLIST.pbix`) visualizing the key metrics for stakeholders.

---

## 🗂️ Repository Structure

```
olist-ecommerce-analytics/
│
├── data/
│   ├── olist_customers_dataset.csv
│   ├── olist_geolocation_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_orders_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_sellers_dataset.csv
│   └── product_category_name_translation.csv
│
├── sql/
│   └── Olist.sql              # Schema creation, data validation & analysis queries
│
├── dashboard/
│   └── DASBOARD_OLIST.pbix    # Power BI dashboard
│
└── README.md
```

---

## 📊 Dataset

This project uses the **[Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)**, containing real commercial data from **~99,000 orders** placed between **2016 and 2018** across multiple Brazilian marketplaces.

| File | Description | Rows |
|---|---|---|
| `olist_customers_dataset.csv` | Customer ID and location (city/state/zip) | ~99K |
| `olist_orders_dataset.csv` | Order status and all timestamp milestones | ~99K |
| `olist_order_items_dataset.csv` | Items per order, price, freight, seller | ~112K |
| `olist_order_payments_dataset.csv` | Payment type, installments, value | ~103K |
| `olist_order_reviews_dataset.csv` | Customer review score & comments | ~104K |
| `olist_products_dataset.csv` | Product category, dimensions, weight | ~33K |
| `olist_sellers_dataset.csv` | Seller ID and location | ~3K |
| `olist_geolocation_dataset.csv` | Zip-code-level lat/long for mapping | ~1M |
| `product_category_name_translation.csv` | Portuguese → English category names | 71 |

> **Data Source Note:** Raw CSVs are not always included in the repo due to file size limits — download them directly from the [Kaggle dataset page](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and place them in the `data/` folder before running the SQL scripts.

---

## 🧩 Database Schema (ERD)

The data was modeled as a **star schema** with `orders` as the central fact table, connected to dimension tables for customers, sellers, products, and payments/reviews.

```
                       ┌───────────────┐
                       │   customers   │
                       └───────┬───────┘
                               │
┌───────────────┐      ┌───────▼───────┐      ┌────────────────┐
│  geolocation   │      │    orders     │      │ order_reviews  │
│ (zip lookup)   │      │  (fact table) │◄─────┤                │
└────────────────┘      └───────┬───────┘      └────────────────┘
                               │
                 ┌─────────────┼──────────────┐
                 │                             │
         ┌───────▼────────┐           ┌────────▼─────────┐
         │  order_items    │           │  order_payments   │
         └───────┬────────┘           └────────────────────┘
                 │
       ┌─────────┼──────────┐
       │                    │
┌──────▼──────┐     ┌───────▼───────┐
│   products   │     │    sellers    │
└──────┬───────┘     └───────────────┘
       │
┌──────▼───────────────┐
│ category_translation  │
└───────────────────────┘
```

**Tables created (`Olist.sql`):**

| Table | Primary Key | Purpose |
|---|---|---|
| `customers` | `customer_id` | Customer identity & location |
| `sellers` | `seller_id` | Seller identity & location |
| `geolocation` | — | Zip-code to lat/long mapping |
| `category_translation` | `product_category_name` | PT → EN category mapping |
| `products` | `product_id` | Product attributes |
| `orders` | `order_id` | Core fact table — order lifecycle timestamps |
| `order_items` | `(order_id, order_item_id)` | Line items — price, freight, seller |
| `order_payments` | `(order_id, payment_sequential)` | Payment method & value |
| `order_reviews` | `review_id` | Customer satisfaction score & comments |

All foreign keys are enforced (`orders → customers`, `order_items → orders/products/sellers`, `order_payments/order_reviews → orders`, `products → category_translation`).

---

## 🛠️ Tech Stack

| Layer | Tool |
|---|---|
| Database | PostgreSQL |
| Query/Analysis | SQL (window functions, CTEs, aggregations) |
| Visualization | Microsoft Power BI |
| Data Source | CSV (Olist public dataset) |

---

## ⚙️ How to Run This Project

### 1. Set up the database
```bash
# Create the database
createdb olist_ecommerce

# Run the schema + validation + analysis script
psql -d olist_ecommerce -f sql/Olist.sql
```

### 2. Import the data
Load each CSV into its matching table **in this order** (required due to foreign key dependencies):

1. `customers`
2. `sellers`
3. `geolocation`
4. `category_translation`
5. `products`
6. `orders`
7. `order_items`
8. `order_payments`
9. `order_reviews`

Example using `psql`'s `\copy`:
```sql
\copy customers FROM 'data/olist_customers_dataset.csv' DELIMITER ',' CSV HEADER;
\copy sellers FROM 'data/olist_sellers_dataset.csv' DELIMITER ',' CSV HEADER;
\copy geolocation FROM 'data/olist_geolocation_dataset.csv' DELIMITER ',' CSV HEADER;
\copy category_translation FROM 'data/product_category_name_translation.csv' DELIMITER ',' CSV HEADER;
\copy products FROM 'data/olist_products_dataset.csv' DELIMITER ',' CSV HEADER;
\copy orders FROM 'data/olist_orders_dataset.csv' DELIMITER ',' CSV HEADER;
\copy order_items FROM 'data/olist_order_items_dataset.csv' DELIMITER ',' CSV HEADER;
\copy order_payments FROM 'data/olist_order_payments_dataset.csv' DELIMITER ',' CSV HEADER;
\copy order_reviews FROM 'data/olist_order_reviews_dataset.csv' DELIMITER ',' CSV HEADER;
```

### 3. Open the dashboard
Open `dashboard/DASBOARD_OLIST.pbix` in **Power BI Desktop**, and either:
- Point the data source to your PostgreSQL database, **or**
- Refresh directly against the CSV files in `data/`.

---

## 🔍 Data Quality Checks

Before analysis, `Olist.sql` runs a full validation pass to ensure trustworthy results:

- ✅ Row counts across all 9 tables
- ✅ Null checks on critical order timestamp fields
- ✅ Orphan record checks (order items / reviews without a matching order, items without a matching product)
- ✅ Impossible date sequences (delivery date before purchase date)
- ✅ Late vs. on-time delivery classification
- ✅ Negative/zero price, freight, and payment value checks
- ✅ Review score range validation (must be 1–5)
- ✅ Root-cause investigation of ₹0 / zero-installment payment records

---

## 📈 Key Analyses (SQL)

The `Olist.sql` script includes 15+ business-focused queries, including:

| # | Analysis | Technique Used |
|---|---|---|
| 1 | Revenue by state | JOIN + GROUP BY |
| 2 | Monthly revenue trend | `DATE_TRUNC` + CTE |
| 3 | Seller ranking by revenue | `RANK() OVER` |
| 4 | Top revenue-generating categories | Multi-table JOIN |
| 5 | Top 10 customers by total spend | Aggregation |
| 6 | Average delivery time by state | `EXTRACT(EPOCH FROM ...)` |
| 7 | Top sellers by revenue | Aggregation + JOIN |
| 8 | Month-over-month growth rate | `LAG() OVER` window function |
| 9 | Top categories by review score | Multi-table JOIN + `HAVING` |
| 10 | Repeat customer identification | `HAVING COUNT(*) > 1` |
| 11 | Top-selling products | Aggregation |
| 12 | Revenue contribution % by state | `SUM() OVER()` window function |
| 13 | Late delivery percentage | Conditional aggregation |
| 14 | Customer Lifetime Value (CLV) | Multi-table JOIN + aggregation |

---

## 📊 Power BI Dashboard

`dashboard/DASBOARD_OLIST.pbix` brings the SQL analysis to life with interactive visuals, including:

- 📌 **Sales Overview** – total revenue, orders, average order value
- 📈 **Monthly Sales Trend** – revenue and order growth over time (2016–2018)
- 🌎 **Geographic Analysis** – revenue and delivery performance by state/city
- 📦 **Delivery Performance** – on-time vs. late delivery rates
- 🏷️ **Category Performance** – top categories by revenue and review score
- 👥 **Customer Insights** – top customers, repeat purchase rate, CLV
- 🏪 **Seller Performance** – top sellers ranked by revenue

> Screenshots can be added here once exported from Power BI:
> `![Dashboard Overview](assets/dashboard_overview.png)`

---

## 💡 Key Insights

- Order volume and revenue show strong growth from **late 2016 through 2018**, with seasonal peaks.
- Delivery performance varies significantly by state — some regions consistently see longer-than-estimated delivery times.
- A small number of product categories and sellers drive a disproportionate share of total revenue (Pareto effect).
- Most customers are one-time buyers; repeat customers represent a valuable but small segment worth targeting for retention.
- Review scores correlate with delivery performance — categories with faster delivery tend to have higher average ratings.

---

## 🚀 Future Improvements

- Automate the CSV → PostgreSQL ETL pipeline (e.g., with Python or Airflow)
- Add RFM (Recency, Frequency, Monetary) customer segmentation
- Integrate geolocation data into map-based visuals in Power BI
- Deploy the dashboard to Power BI Service for live sharing
- Add cohort analysis for customer retention over time

---

## 📎 Data Source & License

Dataset: [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (via Kaggle, provided by Olist Store). Data is anonymized at the business level; customer/order info does not include real personal identifiers.

---

## 🙋‍♂️ Author

**Atul Kumar**

Aspiring Data Analyst | SQL | Power BI | Python | Machine Learning

Connect with me
GitHub: https://github.com/Atul9135
LinkedIn: www.linkedin.com/in/atul-kumar-shaw-
Gmail: akshaw9135@gmail.com

<img width="990" height="650" alt="image" src="https://github.com/user-attachments/assets/36820f62-893d-4fa2-a6e7-10fa44b6c4ea" />

<img width="1008" height="662" alt="image" src="https://github.com/user-attachments/assets/96e9f0bb-c0e6-4d92-a5e2-3fe17047e1bb" />



If you found this project useful, consider giving it a ⭐ on GitHub!
