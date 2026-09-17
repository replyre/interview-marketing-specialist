# Hightouch, ETL & dbt

**Stage: Activate.** The warehouse is full of good data that no marketing tool can see. Hightouch is what gets it back out.

> **One line to remember:** Hightouch is the pipe between your data warehouse and your marketing tools.

📄 [Download the PDF](../pdf/hightouch-dbt.pdf)

If you only read one page in this repo before an interview, make it this one. Reverse-ETL is the box in the pipeline most candidates can't explain.

---

## Contents

1. [ETL](#etl)
2. [Reverse ETL](#reverse-etl)
3. [dbt](#dbt)
4. [How they all connect](#how-they-all-connect)
5. [What Hightouch is](#what-hightouch-is)
6. [Core concepts](#core-concepts)
7. [How it works, step by step](#how-it-works-step-by-step)
8. [Models — writing the SQL](#models--writing-the-sql)
9. [Sync modes](#sync-modes)
10. [Sync frequency](#sync-frequency)
11. [Hightouch → Braze](#hightouch--braze)
12. [Real use cases](#real-use-cases)
13. [Interview points](#interview-points)

---

## ETL

**Extract, Transform, Load.** ETL moves data *into* your warehouse.

| Letter | Full form | What happens |
| --- | --- | --- |
| **E** | Extract | Pull raw data from apps, databases, APIs |
| **T** | Transform | Clean, format, join, calculate |
| **L** | Load | Push cleaned data into the data warehouse |

**The analogy:** a juice factory. Pick the fruit (extract from your app/CRM), squeeze and filter it (transform), pour it into bottles (load into Snowflake/BigQuery).

```
Your App / Website / CRM
        ↓  Extract
  Transform (clean, join, calculate)
        ↓  Load
Data Warehouse (Snowflake / BigQuery)
```

## Reverse ETL

The opposite direction. The warehouse is now the **source**, not the destination.

```
Data Warehouse (Snowflake)
        ↓  Reverse ETL (Hightouch)
Braze / Salesforce / HubSpot / Amplitude
```

**Why it exists:** without it, the data team writes a custom script every time marketing needs a new audience or attribute synced. Hightouch replaces all of that with a low-code interface — write SQL, map fields, done.

## dbt

dbt handles the **T** in ETL. The data team writes SQL in dbt, clean tables come out, and Hightouch syncs those tables onward.

```
Raw messy data in the warehouse
        ↓  dbt runs SQL transformations
Clean, structured tables ready to use
(user_summary, churn_predictions, order_history)
```

**The analogy:** dbt is the chef in the warehouse kitchen — raw ingredients in, prepped dishes out that everyone can cook with.

**Why it matters here:** the data team builds tables like `user_summary` and `churn_predictions`. You write Hightouch models on top of those tables. When dbt finishes running, Hightouch auto-triggers the sync and Braze gets updated.

## How they all connect

This is the pipeline worth memorising end to end.

```
User actions on app
      ↓ ETL
Snowflake (raw data)
      ↓ dbt transforms
Clean tables (user_summary, churn_scores)
      ↓ Hightouch (Reverse ETL)
Braze custom attributes
      ↓ Liquid templating
Personalized campaigns
```

## What Hightouch is

A reverse-ETL tool that:

- Connects to your data warehouse (Snowflake, BigQuery, Redshift)
- Lets you write SQL models to define your data
- Syncs that data to business tools — Braze, HubSpot, Salesforce, Amplitude
- Runs on a schedule or an event trigger
- Requires zero custom engineering after setup

## Core concepts

The building block: **Source → Model → Destination → Sync.**

| Concept | What it is | Example |
| --- | --- | --- |
| **Source** | Where data comes from | Snowflake, BigQuery, Redshift |
| **Model** | SQL query defining your data | `SELECT user_id, tier FROM users` |
| **Destination** | Where data goes | Braze, HubSpot, Salesforce |
| **Sync** | Model + destination + config | Hourly upsert of user attributes |

## How it works, step by step

1. **Connect source** — Snowflake / BigQuery into Hightouch
2. **Write a model** — SQL defining your audience or data
3. **Set destination** — Braze, or any other tool
4. **Map fields** — match SQL columns to Braze attributes
5. **Configure sync** — frequency + behaviour (upsert / mirror)
6. **Run sync** — Hightouch pushes to Braze automatically

## Models — writing the SQL

A model is just a SQL query. **Whatever the query returns is what gets synced.** Keep models focused and fast.

### High-value users

```sql
SELECT
  user_id,
  email,
  total_orders,
  lifetime_value,
  last_order_date,
  preferred_category
FROM analytics.user_summary
WHERE lifetime_value > 5000
  AND last_order_date >= CURRENT_DATE - 30
```

### Churned users

```sql
SELECT
  user_id,
  email,
  days_since_last_login,
  last_active_date
FROM analytics.user_activity
WHERE days_since_last_login > 60
  AND subscription_status = 'active'
```

### Cart abandoners, with product data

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
```

## Sync modes

| Mode | What it does | Use when |
| --- | --- | --- |
| **Upsert** | Insert if new, update if exists | Most common — user attributes |
| **Update only** | Only update existing records | You never want new records created |
| **Insert only** | Only add new records, never update | Append-only logs |
| **Mirror** | Upsert + delete removed records | Keeping the destination in exact sync |

> ⚠️ **Mirror is the dangerous one.** If your SQL accidentally excludes a set of users, mirror mode *deletes them from Braze*. Upsert is the safe default; double-check every mirror sync before enabling it.

That upsert vs mirror distinction gets asked directly in interviews.

## Sync frequency

| Type | How it works |
| --- | --- |
| Manual | Run on demand |
| Scheduled | Every 15 minutes, hourly, daily |
| Event-triggered | Via API, or after a dbt Cloud run completes |

## Hightouch → Braze

Hightouch syncs to Braze in **three** ways. Know all three.

**1. User attributes**

```
SQL Column           →    Braze Custom Attribute
lifetime_value       →    custom_attribute.lifetime_value
user_tier            →    custom_attribute.user_tier
preferred_category   →    custom_attribute.preferred_category
```

**2. Custom events**

```
SQL Column           →    Braze Event
purchase_date        →    event: "made_purchase"
churn_predicted_at   →    event: "churn_risk_detected"
```

**3. Audience sync**

Sync a segment as a Braze Segment or a Canvas entry audience. Users entering or leaving the SQL result auto-enter and auto-exit the Braze audience.

**Identifier mapping — don't skip this:**

```
SQL Column: user_id  →  Braze: external_id
```

This is how Hightouch knows which Braze profile to update. Small detail, and mentioning it unprompted lands well.

## Real use cases

### 1. Sync loyalty tier to Braze

**Problem:** loyalty tier is calculated in Snowflake, but Braze doesn't know about it.

```sql
SELECT
  user_id,
  CASE
    WHEN lifetime_value >= 10000 THEN 'gold'
    WHEN lifetime_value >= 5000  THEN 'silver'
    ELSE 'bronze'
  END AS loyalty_tier,
  lifetime_value,
  total_orders
FROM analytics.user_summary
```

```
Destination: Braze
Identifier:  user_id → Braze external_id
Map:         loyalty_tier → custom_attribute.user_tier
Mode:        Upsert
Frequency:   Every 1 hour
```

Then in Braze Liquid: `{{ custom_attribute.${user_tier} }}`

### 2. Churn risk audience for a Canvas

```sql
SELECT
  user_id,
  email,
  churn_probability_score,
  days_inactive,
  last_purchase_category
FROM ml.churn_predictions
WHERE churn_probability_score > 0.75
  AND subscription_status = 'active'
```

```
Destination: Braze Segment / Canvas entry
Mode:        Mirror (users who recover auto-exit the audience)
Frequency:   Daily at 9 AM
```

This is the legitimate use of mirror — you *want* recovered users removed.

### 3. Trigger Braze events from the warehouse

**Problem:** a subscription lapse happened in the backend and was never tracked in Braze.

```sql
SELECT
  user_id,
  subscription_end_date,
  plan_name,
  'subscription_lapsed' AS event_name
FROM subscriptions
WHERE status_changed_at >= CURRENT_TIMESTAMP - INTERVAL '24 hours'
  AND new_status = 'lapsed'
```

```
Destination: Braze (Custom Event)
Event name:  subscription_lapsed
Properties:  subscription_end_date, plan_name
```

That event triggers a win-back Canvas.

### 4. dbt + Hightouch

```
dbt model runs
      ↓ data is transformed
      ↓ Hightouch detects the dbt run completed
      ↓ auto-triggers the sync
      ↓ Braze gets updated attributes
```

No duplicated SQL. dbt owns transformation, Hightouch owns syncing.

## Interview points

- "Hightouch closes the gap between your data warehouse and Braze."
- Know **upsert vs mirror** cold — very commonly asked.
- Always mention **identifier mapping** (`user_id` → Braze `external_id`). Small detail, big impression.
- Mention the **dbt + Hightouch** trigger integration — it shows pipeline-level thinking.
- Know all three Braze sync types: attributes, events, audiences.
- Say the full pipeline: ETL → dbt → Hightouch → Braze → Liquid → campaign.
- A concrete example: "We used Hightouch to sync ML churn scores from Snowflake into Braze custom attributes, then used those in a Canvas to trigger win-back flows."

### Quick revision

| Topic | Key point |
| --- | --- |
| ETL | Extract → Transform → Load, into the warehouse |
| Reverse ETL | Out of the warehouse, into business tools |
| dbt | Transforms raw data into clean tables — the T in ETL |
| Hightouch | Reverse-ETL tool — warehouse to Braze / HubSpot |
| Model | SQL query that defines what gets synced |
| Source | Your data warehouse |
| Destination | Braze, Salesforce, HubSpot, etc. |
| Upsert | Insert new + update existing (most common) |
| Mirror | Upsert + delete removed records (use carefully) |
| Identifier | `user_id` → Braze `external_id` |

---

**Previous:** [05 — Snowflake & BigQuery](./05-warehouse.md) · **Next:** [07 — Braze](./07-braze.md) · [Back to all topics](../README.md)
