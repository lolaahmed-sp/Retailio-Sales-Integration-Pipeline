# Retailio Sales Integration Pipeline

## Project Overview
Retailio Commerce is a U.S. retail and e-commerce company that 
replaced its fragmented manual reporting process with an automated 
cloud-native ELT pipeline. This project connects Google Drive as 
the data source to MotherDuck as the cloud warehouse via Airbyte 
Cloud, enabling daily automated data syncs and SQL-based analytics.

---

## Pipeline Architecture
### Medallion Layers
| Layer | Location | Description |
|-------|----------|-------------|
| Bronze | raw.sales / raw.customers / raw.products | Raw ingested data — unmodified |
| Gold | raw.sales_summary / raw.top_products | Analytical views — aggregated and query-ready |

---

## Technology Stack

| Tool | Role |
|------|------|
| Google Drive | Source storage for raw CSV files |
| Airbyte Cloud | Automated ELT — extract and load on daily schedule |
| MotherDuck (DuckDB) | Cloud SQL warehouse — store, transform and analyse |
| DuckDB SQL | Type casting, aggregation, view creation, validation |

---

## Datasets

| Table | Rows | Primary Key |
|-------|------|-------------|
| sales | 12,000 | order_id |
| customers | 5,000 | customer_id |
| products | 12,000 | product_id |

### Entity Relationships
- sales → customers via `customer_id` (Many to One)
- sales → products via `product_id` (Many to One)

---

## Database Structure
GD_Retalio_DB
   raw
   customers     (table)
   products      (table)
   sales         (table)
   sales_summary (view)
   top_products  (view)

   ---

## Week 1 — Data Integration

### Steps Completed
- Configured Google Drive as Airbyte source connector
- Configured MotherDuck as Airbyte destination connector
- Set up three streams: sales, customers, products
- Sync mode: Full Refresh | Overwrite
- Schedule: Every 24 hours (automated)

### Milestone
Data successfully flows from Google Drive → Airbyte → MotherDuck 

---

## Week 2 — Validation & Analytics

### Data Validation Results

| Check | Result | Status |
|-------|--------|--------|
| Sales row count | 12,000 | Pass |
| Customers row count | 5,000 | Pass |
| Products row count | 12,000 | Pass |
| Null checks — all key columns | 0 nulls | Pass |
| Value ranges — sales, profit, discount | Within range | Pass |
| Value ranges — price, stock, ratings | Within range | Pass |
| FK customer_id alignment | 0 unmatched | Pass |
| FK product_id alignment | 12,000 unmatched | Flag |

### Data Integrity Finding
Sales and products tables use different product_id formats:
- sales.product_id → category-prefix format e.g. `T-C-0134`
- products.product_id → numeric P-format e.g. `P000001`
- Recommendation: align product_id naming convention at source

### Analytical Views Created

**sales_summary** — aggregates sales by region, state, 
category, sub_category and segment

**top_products** — aggregates sales by product, category 
and sub_category ranked by revenue

### Milestone
End-to-end pipeline validated and analytics-ready 

---

## Validation SQL Scripts

```sql
-- Record count check
SELECT 'sales' AS table_name, COUNT(*) AS total_rows 
FROM raw.sales
UNION ALL
SELECT 'customers', COUNT(*) FROM raw.customers
UNION ALL
SELECT 'products', COUNT(*) FROM raw.products;

-- Null check example
SELECT
  COUNT(CASE WHEN order_id IS NULL THEN 1 END) AS null_order_id,
  COUNT(CASE WHEN customer_id IS NULL THEN 1 END) AS null_customer_id,
  COUNT(CASE WHEN product_id IS NULL THEN 1 END) AS null_product_id
FROM raw.sales;
```

---

## Analytical View Queries

```sql
-- Sales Summary View
CREATE OR REPLACE VIEW raw.sales_summary AS
SELECT
  region, state, category, sub_category, segment,
  COUNT(DISTINCT order_id) AS total_orders,
  SUM(CAST(quantity AS INTEGER)) AS total_units_sold,
  ROUND(SUM(CAST(sales AS DOUBLE)), 2) AS total_revenue,
  ROUND(SUM(CAST(profit AS DOUBLE)), 2) AS total_profit,
  ROUND(AVG(CAST(discount AS DOUBLE))*100, 1) AS avg_discount_pct
FROM raw.sales
WHERE sales IS NOT NULL AND profit IS NOT NULL
GROUP BY region, state, category, sub_category, segment
ORDER BY total_revenue DESC;

-- Top Products View
CREATE OR REPLACE VIEW raw.top_products AS
SELECT
  product_id, product_name, category, sub_category,
  COUNT(DISTINCT order_id) AS total_orders,
  SUM(CAST(quantity AS INTEGER)) AS total_units_sold,
  ROUND(SUM(CAST(sales AS DOUBLE)), 2) AS total_revenue,
  ROUND(SUM(CAST(profit AS DOUBLE)), 2) AS total_profit,
  ROUND(AVG(CAST(discount AS DOUBLE))*100, 1) AS avg_discount_pct
FROM raw.sales
WHERE sales IS NOT NULL AND profit IS NOT NULL
GROUP BY product_id, product_name, category, sub_category
ORDER BY total_revenue DESC;
```

---

## Project Objectives — Final Status

| Objective | Status |
|-----------|--------|
| Automate integration workflow | Complete |
| Validate end-to-end data consistency | Complete |
| Enable analytics-ready data access | Complete |
| Build reusable scalable pipeline | Complete |

---

## Lola Ahmed
Project completed as part of a Data Engineering internship programme.
Duration: 2 weeks
Tools: Google Drive · Airbyte Cloud · MotherDuck · DuckDB SQL




