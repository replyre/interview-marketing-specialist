# Snowflake & BigQuery

**Stage: Store.** Every event Segment collects lands here, raw. This is where it lives before dbt cleans it and Hightouch sends it back out.

> **One line to remember:** A data warehouse is not your app database. App DB = fast reads and writes for the live product. Data warehouse = fast analytics over billions of rows of history.

📄 [Download the PDF](../pdf/snowflake-bigquery.pdf)

---

## Contents

1. [What a data warehouse is](#what-a-data-warehouse-is)
2. [Snowflake](#snowflake)
3. [BigQuery](#bigquery)
4. [Snowflake vs BigQuery](#snowflake-vs-bigquery)
5. [Query patterns you'll actually write](#query-patterns-youll-actually-write)
6. [Where this sits in the job](#where-this-sits-in-the-job)
7. [Interview points](#interview-points)

---

## What a data warehouse is

Both Snowflake and BigQuery are cloud data warehouses — they store enormous amounts of data and let you query it with SQL.

**The analogy:** a warehouse is a huge library. Every book (data) is organised on shelves (tables), and SQL is how you find what you need.

```
Your App DB (MySQL/PostgreSQL)    Data Warehouse (Snowflake/BigQuery)
──────────────────────────────    ───────────────────────────────────
Stores live app data              Stores all historical data
Fast for single records           Fast for millions/billions of rows
Powers your product               Powers your analytics
Small storage                     Massive storage
Not for heavy analytics           Built for heavy analytics
```

| | Snowflake | BigQuery |
| --- | --- | --- |
| Made by | Snowflake Inc. | Google |
| Cloud | AWS / Azure / GCP | Google Cloud only |
| Best known for | Flexibility & multi-cloud | Speed & serverless |
| Used with | Hightouch, dbt, Segment | Looker, dbt, Segment |

## Snowflake

Snowflake's one genuinely distinctive feature: **compute and storage are completely separate.** You scale them independently. This is the thing to mention.

### Structure — Database → Schema → Table

```
ANALYTICS_DB
  └── marketing
        └── user_summary
        └── campaign_performance
  └── product
        └── events
        └── sessions
```

```sql
SELECT * FROM ANALYTICS_DB.marketing.user_summary
```

### Virtual warehouses (compute)

A Virtual Warehouse is the compute engine that runs your queries.

```
Sizes: XS → S → M → L → XL → 2XL → 4XL
Bigger = faster queries = more cost

Small warehouse → light queries, reports, Hightouch models
Large warehouse → heavy ML models, big dbt transforms
```

You can scale compute up and down without touching the data. That separation is what makes Snowflake flexible and cost-efficient.

### Time Travel

Query historical data — see what a table looked like at a point in the past.

```sql
-- The table as it was 1 hour ago
SELECT * FROM user_summary
AT (OFFSET => -3600);

-- The table as it was at a specific timestamp
SELECT * FROM user_summary
AT (TIMESTAMP => '2024-03-14 09:00:00');
```

Default retention is 1 day; Enterprise goes up to 90. Excellent for recovering data someone deleted or overwrote by accident.

### Zero-copy cloning

Create an instant copy of a table or database without duplicating storage.

```sql
CREATE TABLE user_summary_test
CLONE user_summary;
```

Storage is only duplicated once you change the clone. Ideal for testing a Hightouch query or a dbt model without touching production.

### Stages — loading data

A stage is a temporary location for loading external data in.

```sql
CREATE STAGE my_stage;

COPY INTO user_summary
FROM @my_stage/users.csv
FILE_FORMAT = (TYPE = 'CSV');
```

### Snowflake SQL worth knowing

```sql
-- Dates
CURRENT_DATE
CURRENT_TIMESTAMP
DATEADD('day', -30, CURRENT_DATE)
DATEDIFF('day', start_date, end_date)

-- Strings
UPPER(column)
LOWER(column)
TRIM(column)
CONCAT(first_name, ' ', last_name)

-- Conditional / nulls
IFF(condition, true_value, false_value)
NVL(column, 'default_value')        -- handle nulls
COALESCE(col1, col2, 'fallback')    -- first non-null
```

## BigQuery

BigQuery is **serverless** — no warehouse to manage, Google handles compute. But you **pay per byte scanned**, which changes how you write SQL.

### Structure — Project → Dataset → Table

```
my-company-project
  └── marketing
        └── user_summary
        └── campaign_data
  └── analytics
        └── events
        └── sessions
```

```sql
SELECT * FROM `my-company-project.marketing.user_summary`
```

Note the backticks — they're required.

### Serverless

```
Snowflake: choose a warehouse size → start it → run query → pay per second
BigQuery:  just write SQL → Google auto-scales → pay per GB scanned
```

### Pricing

On-demand: **$5 per TB scanned.**

```
Bad query  → scans 500GB → costs $2.50
Good query → scans 5GB   → costs $0.025
```

Efficient SQL in BigQuery is literally money. Partitioning and clustering are the two tools for it.

### Partitioning — the most important BigQuery concept

Partitioning splits a huge table into chunks by a date column, so queries scan only the relevant chunk.

```
Without partitioning:
  Table: 3 years of events = 10TB
  Query: "give me yesterday's events" → scans all 10TB

With date partitioning:
  Same query → scans yesterday's partition only ≈ 10GB
```

```sql
CREATE TABLE `project.dataset.events`
PARTITION BY DATE(event_timestamp)
OPTIONS (partition_expiration_days = 365)
AS SELECT * FROM `project.dataset.raw_events`;
```

```sql
-- You must filter on the partition column for it to be used
SELECT user_id, event_name
FROM `project.dataset.events`
WHERE DATE(event_timestamp) = '2024-03-14'   -- ← uses the partition
```

Creating a partition and then not filtering on it buys you nothing. That's the trap.

### Clustering — optimise within partitions

Clustering organises data inside partitions by a column, speeding up queries that filter or group by it.

```sql
CREATE TABLE `project.dataset.events`
PARTITION BY DATE(event_timestamp)
CLUSTER BY user_id, event_name
AS SELECT * FROM raw_events;
```

```sql
-- Now fast AND cheap
SELECT
  user_id,
  COUNT(*)   AS order_count,
  SUM(price) AS total_spend
FROM `project.dataset.events`
WHERE DATE(event_timestamp) BETWEEN '2024-01-01' AND '2024-03-14'
  AND event_name = 'order_placed'    -- uses clustering
GROUP BY user_id
```

### Nested and repeated fields

BigQuery natively supports arrays and structs inside a single row.

```sql
-- Access a nested struct field
SELECT
  user_id,
  event_properties.product_name,
  event_properties.price,
  event_properties.category
FROM `project.dataset.events`
```

```sql
-- UNNEST an array into rows
SELECT
  order_id,
  item.name,
  item.price
FROM `project.dataset.orders`,
UNNEST(items) AS item
```

### BigQuery-specific SQL

```sql
-- Fast unique count on large tables
SELECT
  event_name,
  APPROX_COUNT_DISTINCT(user_id) AS unique_users
FROM `project.dataset.events`
GROUP BY event_name

-- Dates
WHERE DATE(event_timestamp) = CURRENT_DATE()
WHERE DATE(event_timestamp) >= DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)

-- Nulls
IFNULL(column, 'default')
COALESCE(col1, col2, 'fallback')
```

## Snowflake vs BigQuery

| Feature | Snowflake | BigQuery |
| --- | --- | --- |
| Compute | Virtual Warehouses (you manage) | Serverless (auto-managed) |
| Pricing | Per compute time | Per data scanned |
| Multi-cloud | AWS, Azure, GCP | GCP only |
| Time Travel | Up to 90 days | Limited |
| Zero-copy cloning | Native | Not native |
| Partitioning | Supported | Very powerful |
| Nested data | Limited | Native arrays & structs |
| Scaling | Manual (choose a size) | Automatic |
| Best for | Flexibility, multi-cloud | Speed, Google ecosystem |

For an interview: **Snowflake = more control and multi-cloud. BigQuery = fully automatic and the GCP ecosystem.** Know the trade-offs, not just the feature list.

## Query patterns you'll actually write

These are the shapes that come up for Hightouch models, segmentation and reporting.

### User segmentation (a Hightouch model)

```sql
SELECT
  user_id,
  email,
  lifetime_value,
  total_orders,
  CASE
    WHEN lifetime_value >= 10000 THEN 'gold'
    WHEN lifetime_value >= 5000  THEN 'silver'
    ELSE 'bronze'
  END AS loyalty_tier,
  last_active_date,
  preferred_category
FROM analytics.user_summary
WHERE last_active_date >= CURRENT_DATE - 30
  AND subscription_status = 'active'
```

### Funnel analysis

```sql
SELECT
  COUNT(DISTINCT CASE WHEN event_name = 'app_opened'     THEN user_id END) AS step1_app_opened,
  COUNT(DISTINCT CASE WHEN event_name = 'product_viewed' THEN user_id END) AS step2_product_viewed,
  COUNT(DISTINCT CASE WHEN event_name = 'add_to_cart'    THEN user_id END) AS step3_add_to_cart,
  COUNT(DISTINCT CASE WHEN event_name = 'order_placed'   THEN user_id END) AS step4_order_placed
FROM events
WHERE event_date >= CURRENT_DATE - 30
```

### Retention

```sql
SELECT
  signup_date,
  COUNT(DISTINCT a.user_id) AS signed_up,
  COUNT(DISTINCT b.user_id) AS retained_day7,
  ROUND(COUNT(DISTINCT b.user_id) * 100.0 /
        COUNT(DISTINCT a.user_id), 2) AS d7_retention_pct
FROM signups a
LEFT JOIN activity b
  ON  a.user_id = b.user_id
  AND DATEDIFF('day', a.signup_date, b.activity_date) = 7
GROUP BY signup_date
ORDER BY signup_date
```

### Churn risk segment

```sql
SELECT
  user_id,
  email,
  last_order_date,
  DATEDIFF('day', last_order_date, CURRENT_DATE) AS days_since_order,
  total_orders,
  lifetime_value
FROM analytics.user_summary
WHERE DATEDIFF('day', last_order_date, CURRENT_DATE) BETWEEN 30 AND 60
  AND subscription_status = 'active'
ORDER BY lifetime_value DESC
```

### Cart abandoners

```sql
SELECT
  u.user_id,
  u.email,
  c.product_name,
  c.product_price,
  c.cart_created_at,
  DATEDIFF('hour', c.cart_created_at, CURRENT_TIMESTAMP) AS hours_abandoned
FROM users u
JOIN carts c ON u.user_id = c.user_id
WHERE c.status = 'abandoned'
  AND c.cart_created_at >= CURRENT_DATE - 7
ORDER BY hours_abandoned ASC
```

### Campaign performance report

```sql
SELECT
  campaign_name,
  COUNT(DISTINCT user_id) AS users_targeted,
  COUNT(DISTINCT CASE WHEN opened = true    THEN user_id END) AS opened,
  COUNT(DISTINCT CASE WHEN converted = true THEN user_id END) AS converted,
  ROUND(COUNT(DISTINCT CASE WHEN opened = true THEN user_id END) * 100.0 /
        COUNT(DISTINCT user_id), 2) AS open_rate_pct,
  ROUND(COUNT(DISTINCT CASE WHEN converted = true THEN user_id END) * 100.0 /
        COUNT(DISTINCT user_id), 2) AS conversion_rate_pct
FROM campaign_events
WHERE campaign_date >= CURRENT_DATE - 30
GROUP BY campaign_name
ORDER BY conversion_rate_pct DESC
```

## Where this sits in the job

You're not a data engineer. You do need to read and write SQL confidently, because the warehouse is what powers your campaigns.

```
User actions on app
      ↓ Segment tracks events
      ↓ stores raw data in
Snowflake / BigQuery
      ↓ dbt transforms raw → clean tables
      ↓ Hightouch reads those tables via SQL models
      ↓ syncs to Braze as custom attributes
      ↓ Liquid personalizes campaigns
```

| Task | How you use the warehouse |
| --- | --- |
| Write Hightouch models | SQL queries on dbt clean tables |
| Build user segments | Filter users by behaviour and attributes |
| Validate Segment data | Check raw events landed correctly |
| Campaign reporting | Query performance data |
| Funnel analysis | Write funnel SQL for quick insight |
| Churn / retention | Query activity tables |

## Interview points

- "Both are cloud data warehouses — Snowflake gives more control, BigQuery is fully serverless."
- Mention Snowflake's **compute/storage separation**. It's the distinctive thing about the product.
- Mention **BigQuery partitioning** — it shows you think about cost and performance, not just correctness.
- **Time Travel** is a good depth signal.
- The connection that matters: "I write SQL models in Snowflake/BigQuery, Hightouch reads them and syncs to Braze."
- Mention **dbt sits on top of both**, transforming raw data into clean models.
- One line worth memorising: "Partitioning is not optional on large tables — it directly affects cost and performance."
- A concrete example: "We had a Hightouch model on a Snowflake dbt table that segmented users by loyalty tier — synced hourly to Braze custom attributes and used in Liquid for personalization."

### Quick revision

| Topic | Snowflake | BigQuery |
| --- | --- | --- |
| Structure | DB → Schema → Table | Project → Dataset → Table |
| Compute | Virtual Warehouses | Serverless |
| Pricing | Per compute second | Per GB scanned |
| Unique feature | Time Travel + zero-copy cloning | Partitioning + nested data |
| Multi-cloud | Yes | GCP only |
| Best for | Flexibility | Speed + Google ecosystem |

---

**Previous:** [04 — SQL](./04-sql.md) · **Next:** [06 — Hightouch, ETL & dbt](./06-hightouch.md) · [Back to all topics](../README.md)
