# SQL for CRM & Lifecycle Marketing

**Stage: Query.** The warehouse holds everything. SQL is how you get the right users out of it at the right time.

> You don't need to be a data engineer. You need to write clean, correct SQL that pulls the right users at the right time.

📄 [Download the PDF](../pdf/sql.pdf)

Read top to bottom the first time — each concept builds on the last. ⚠️ marks an interview trap.

---

## Contents

1. [Why SQL matters here](#why-sql-matters-here)
2. [The core tables](#the-core-tables)
3. [SELECT, WHERE, ORDER BY](#select-where-order-by)
4. [GROUP BY, aggregations, HAVING](#group-by-aggregations-having)
5. [JOINs](#joins)
6. [CTEs](#ctes)
7. [CASE WHEN](#case-when)
8. [Subqueries](#subqueries)
9. [Date & time functions](#date--time-functions)
10. [Window functions](#window-functions)
11. [Customer segmentation queries](#customer-segmentation-queries)
12. [Funnel & conversion analysis](#funnel--conversion-analysis)
13. [Cohort & retention analysis](#cohort--retention-analysis)
14. [Campaign performance reporting](#campaign-performance-reporting)
15. [Hightouch model queries](#hightouch-model-queries)
16. [Cheat sheet](#cheat-sheet)
17. [Common mistakes](#common-mistakes)

**Study path:** sections 3–5 (beginner) → 6–9 (intermediate) → 10–15 (advanced).

---

## Why SQL matters here

In a CRM or lifecycle role, SQL is how you:

- Build audience segments ("users who signed up 30 days ago and haven't purchased")
- Write Hightouch model queries that sync Snowflake data into Braze
- Report on campaign performance — open rates, conversion rates, revenue
- Run cohort and retention analysis
- Validate event tracking — check the right data is actually landing in the warehouse

```
User events → Segment CDP → Snowflake (data warehouse)
                                    ↓
                              Hightouch (SQL model)
                                    ↓
                            Braze (segments + attributes)
                                    ↓
                         Email / Push / SMS campaigns
```

## The core tables

Know your tables before writing anything complex.

| Table | What it contains | Key columns |
| --- | --- | --- |
| `users` | One row per user | `user_id`, `email`, `signup_date`, `country`, `status`, `plan_type` |
| `orders` | One row per transaction | `order_id`, `user_id`, `amount`, `created_at`, `status` |
| `user_events` | One row per tracked event | `event_id`, `user_id`, `event_name`, `event_time`, `properties` |
| `campaign_sends` | Braze campaign activity | `user_id`, `campaign_name`, `send_date`, `event_name` (open/click/convert) |
| `subscriptions` | Plan / subscription data | `user_id`, `plan_name`, `start_date`, `end_date`, `mrr` |

> In an interview or on the job, ask *"can you walk me through the schema?"* before writing complex queries. It reads as maturity, not ignorance.

## SELECT, WHERE, ORDER BY

`SELECT` picks columns. `WHERE` filters rows. `ORDER BY` sorts.

```sql
SELECT column1, column2
FROM table_name
WHERE condition
ORDER BY column1 DESC;
```

**Active users who signed up in the last 30 days** — a welcome campaign audience.

```sql
SELECT
    user_id,
    email,
    signup_date,
    country
FROM users
WHERE
    status = 'active'
    AND signup_date >= CURRENT_DATE - INTERVAL '30 days'
ORDER BY signup_date DESC;
```

**UK users on a paid plan.**

```sql
SELECT
    user_id,
    email,
    plan_type,
    signup_date
FROM users
WHERE
    country = 'GB'
    AND plan_type != 'free'
    AND status = 'active';
```

Use `!=` or `<>` for "not equal" — both work in Snowflake. `AND` means all conditions must be true; `OR` means any one.

## GROUP BY, aggregations, HAVING

`GROUP BY` collapses many rows into groups; aggregations calculate something per group.

| Function | What it does |
| --- | --- |
| `COUNT(*)` | Count all rows |
| `COUNT(DISTINCT col)` | Count unique values |
| `SUM(col)` | Add up values |
| `AVG(col)` | Average |
| `MAX(col)` / `MIN(col)` | Highest / lowest |

**Users per country, only countries above 500.**

```sql
SELECT
    country,
    COUNT(DISTINCT user_id)    AS total_users,
    ROUND(AVG(total_spend), 2) AS avg_lifetime_value
FROM users
GROUP BY country
HAVING COUNT(DISTINCT user_id) > 500
ORDER BY total_users DESC;
```

**Orders and spend per user.**

```sql
SELECT
    user_id,
    COUNT(order_id) AS total_orders,
    SUM(amount)     AS lifetime_value,
    MAX(created_at) AS last_order_date
FROM orders
WHERE status = 'completed'
GROUP BY user_id;
```

### ⚠️ WHERE vs HAVING — the classic question

**`WHERE` filters rows BEFORE grouping. `HAVING` filters groups AFTER aggregation.** You cannot use `WHERE` with `SUM()`, `COUNT()` and friends.

```sql
-- WRONG — this errors
SELECT country, COUNT(user_id) AS total
FROM users
WHERE COUNT(user_id) > 100
GROUP BY country;

-- CORRECT
SELECT country, COUNT(user_id) AS total
FROM users
GROUP BY country
HAVING COUNT(user_id) > 100;
```

## JOINs

```
Table A (users)     Table B (orders)
  [A only] | [A ∩ B] | [B only]

INNER JOIN  → only the overlap (A ∩ B)
LEFT JOIN   → all of A, plus B where it matches (NULLs where no match)
RIGHT JOIN  → all of B, plus A where it matches (rare — just flip the tables)
FULL OUTER  → everything from both
```

**INNER JOIN — users and their orders.**

```sql
SELECT
    u.user_id,
    u.email,
    o.order_id,
    o.amount,
    o.created_at
FROM users u
INNER JOIN orders o ON u.user_id = o.user_id
WHERE o.status = 'completed';
```

**LEFT JOIN — users who have NEVER ordered.** One of the most common patterns in CRM.

```sql
SELECT
    u.user_id,
    u.email,
    u.signup_date
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
WHERE o.order_id IS NULL   -- NULL means no matching order exists
  AND u.status = 'active';
```

> **`LEFT JOIN` + `WHERE right_table.col IS NULL` = "users who never did X".** Memorise this. You will use it constantly.

**Multiple JOINs — user info + order total + last event.**

```sql
SELECT
    u.user_id,
    u.email,
    u.plan_type,
    COALESCE(o.total_spend, 0) AS lifetime_value,
    e.last_event_time
FROM users u
LEFT JOIN (
    SELECT user_id, SUM(amount) AS total_spend
    FROM orders
    WHERE status = 'completed'
    GROUP BY user_id
) o ON u.user_id = o.user_id
LEFT JOIN (
    SELECT user_id, MAX(event_time) AS last_event_time
    FROM user_events
    GROUP BY user_id
) e ON u.user_id = e.user_id;
```

`COALESCE(value, 0)` replaces NULL with 0 — use it wherever a LEFT JOIN might produce NULLs.

## CTEs

A CTE is a named temporary result set defined with `WITH`. It makes long queries readable, and it's the standard way to write Hightouch models.

```sql
WITH cte_name AS (
    SELECT ... FROM ...
),
another_cte AS (
    SELECT ... FROM cte_name
)
SELECT * FROM another_cte;
```

**Users who haven't purchased in 30–90 days** — a churn-risk winback segment.

```sql
WITH last_purchase AS (
    -- Step 1: each user's most recent order
    SELECT
        user_id,
        MAX(created_at) AS last_order_date
    FROM orders
    WHERE status = 'completed'
    GROUP BY user_id
),
days_since AS (
    -- Step 2: days since that order
    SELECT
        user_id,
        last_order_date,
        DATEDIFF('day', last_order_date, CURRENT_DATE) AS days_inactive
    FROM last_purchase
)
-- Step 3: join to users, filter to the at-risk range
SELECT
    u.user_id,
    u.email,
    u.country,
    ds.last_order_date,
    ds.days_inactive
FROM users u
INNER JOIN days_since ds ON u.user_id = ds.user_id
WHERE
    ds.days_inactive BETWEEN 30 AND 90
    AND u.status = 'active'
    AND u.unsubscribed = FALSE
ORDER BY ds.days_inactive DESC;
```

CTEs are not *faster* than subqueries — they're more readable. Snowflake's planner treats them similarly. Say that if asked; a lot of people assume otherwise.

## CASE WHEN

SQL's if/else — creates new columns based on conditions.

```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE default_result
END AS new_column_name
```

**Tag users by engagement tier.**

```sql
SELECT
    user_id,
    email,
    days_since_last_login,
    CASE
        WHEN days_since_last_login <= 7  THEN 'highly_active'
        WHEN days_since_last_login <= 30 THEN 'active'
        WHEN days_since_last_login <= 90 THEN 'at_risk'
        ELSE                                  'churned'
    END AS engagement_tier
FROM user_activity_summary;
```

**Count users at each funnel step** — pivot-style reporting without pivoting.

```sql
SELECT
    COUNT(CASE WHEN event_name = 'signup_completed' THEN user_id END) AS signups,
    COUNT(CASE WHEN event_name = 'email_verified'   THEN user_id END) AS verified,
    COUNT(CASE WHEN event_name = 'first_purchase'   THEN user_id END) AS purchasers
FROM user_events
WHERE event_time >= CURRENT_DATE - INTERVAL '30 days';
```

`CASE WHEN` inside `COUNT()` is one of the most useful patterns for funnel and campaign reports.

## Subqueries

A query inside another query — can go in `SELECT`, `FROM` or `WHERE`.

**In WHERE — users spending above average.**

```sql
SELECT user_id, email, total_spend
FROM user_summary
WHERE total_spend > (
    SELECT AVG(total_spend) FROM user_summary
);
```

**In FROM (inline view)** — same as a CTE, written inline. Use a CTE for anything longer than ~5 lines.

```sql
SELECT u.email, order_summary.total_orders
FROM users u
JOIN (
    SELECT user_id, COUNT(*) AS total_orders
    FROM orders
    GROUP BY user_id
) order_summary ON u.user_id = order_summary.user_id;
```

### ⚠️ Avoid `NOT IN` when the subquery can return NULLs

If the subquery returns even one NULL, the whole `NOT IN` silently returns no rows. No error, just an empty result.

```sql
-- RISKY
WHERE user_id NOT IN (SELECT user_id FROM unsubscribed_users)

-- SAFE
LEFT JOIN unsubscribed_users u2 ON users.user_id = u2.user_id
WHERE u2.user_id IS NULL
```

## Date & time functions

Most CRM queries involve time ranges, recency and date math.

| Function | Result |
| --- | --- |
| `CURRENT_DATE` | Today's date |
| `CURRENT_TIMESTAMP` | Now, with time |
| `DATEADD('day', -30, CURRENT_DATE)` | 30 days ago |
| `DATEDIFF('day', start_date, end_date)` | Days between, as an integer |
| `DATE_TRUNC('month', date_col)` | First day of the month |
| `EXTRACT(YEAR FROM date_col)` | Year number |
| `TO_DATE('2024-01-15')` | String to date |
| `CONVERT_TIMEZONE('UTC', 'America/New_York', ts)` | Timezone conversion |

**Users who signed up 60–90 days ago.**

```sql
SELECT user_id, email, signup_date
FROM users
WHERE signup_date BETWEEN
    DATEADD('day', -90, CURRENT_DATE)
    AND DATEADD('day', -60, CURRENT_DATE);
```

**Weekly engagement trend.**

```sql
SELECT
    DATE_TRUNC('week', event_time) AS week,
    COUNT(DISTINCT user_id)        AS active_users,
    COUNT(*)                       AS total_events
FROM user_events
WHERE event_name = 'app_open'
  AND event_time >= DATEADD('month', -3, CURRENT_DATE)
GROUP BY 1
ORDER BY 1;
```

`GROUP BY 1` means "group by the first column in the SELECT list" — shorthand that saves retyping the expression.

## Window functions

Window functions compute a value across a set of related rows **without collapsing them** the way `GROUP BY` does. Every row keeps its identity.

```sql
FUNCTION() OVER (
    PARTITION BY column    -- group rows into windows, but keep all rows
    ORDER BY column        -- order within each window
)
```

| Function | What it does | CRM use case |
| --- | --- | --- |
| `ROW_NUMBER()` | Unique sequential number per partition | Tag first purchase, first session |
| `RANK()` | Rank with gaps for ties (1,2,2,4) | Leaderboards |
| `DENSE_RANK()` | Rank without gaps (1,2,2,3) | Tier assignment |
| `LAG(col, n)` | Value n rows before | Previous order amount, MoM comparison |
| `LEAD(col, n)` | Value n rows after | Days to next purchase |
| `NTILE(n)` | Divide into n equal buckets | RFM quintile scoring |
| `PERCENT_RANK()` | Relative rank, 0.0–1.0 | Top 10% audiences |
| `FIRST_VALUE(col)` | First value in the window | Cohort size for retention % |
| `SUM() OVER()` | Running total | Cumulative spend per user |

**ROW_NUMBER — sequence each user's orders.**

```sql
SELECT
    user_id,
    order_id,
    amount,
    created_at,
    ROW_NUMBER() OVER (
        PARTITION BY user_id
        ORDER BY created_at ASC
    ) AS order_number   -- 1 = first order, 2 = second
FROM orders
WHERE status = 'completed';
```

Only first purchases — the trigger for a first-purchase celebration email:

```sql
WITH ranked AS (
    SELECT
        user_id, order_id, amount, created_at,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at ASC) AS order_number
    FROM orders
    WHERE status = 'completed'
)
SELECT * FROM ranked WHERE order_number = 1;
```

**LAG — month-over-month revenue per channel.**

```sql
WITH monthly AS (
    SELECT
        channel,
        DATE_TRUNC('month', created_at) AS month,
        SUM(amount)                     AS revenue
    FROM orders
    GROUP BY 1, 2
)
SELECT
    channel,
    month,
    revenue,
    LAG(revenue) OVER (PARTITION BY channel ORDER BY month) AS prev_month_revenue,
    ROUND(
        (revenue - LAG(revenue) OVER (PARTITION BY channel ORDER BY month))
        * 100.0
        / NULLIF(LAG(revenue) OVER (PARTITION BY channel ORDER BY month), 0)
    , 1) AS mom_growth_pct
FROM monthly
ORDER BY channel, month;
```

**NTILE — RFM scoring.**

```sql
SELECT
    user_id,
    last_purchase_date,
    frequency,
    monetary,
    NTILE(5) OVER (ORDER BY last_purchase_date DESC) AS recency_score,
    NTILE(5) OVER (ORDER BY frequency ASC)           AS frequency_score,
    NTILE(5) OVER (ORDER BY monetary ASC)            AS monetary_score
FROM user_purchase_summary;
```

**PERCENT_RANK — top 10% seed audience.**

```sql
WITH ranked AS (
    SELECT
        user_id,
        total_spend_6m,
        PERCENT_RANK() OVER (ORDER BY total_spend_6m ASC) AS spend_percentile
    FROM spenders
)
SELECT user_id, total_spend_6m
FROM ranked
WHERE spend_percentile >= 0.90;
```

**FIRST_VALUE — retention percentage.**

```sql
SELECT
    cohort_month,
    months_since_signup,
    active_users,
    FIRST_VALUE(active_users) OVER (
        PARTITION BY cohort_month ORDER BY months_since_signup
    ) AS cohort_size,
    ROUND(
        active_users * 100.0 /
        FIRST_VALUE(active_users) OVER (
            PARTITION BY cohort_month ORDER BY months_since_signup
        )
    , 1) AS retention_pct
FROM cohort_activity;
```

### ⚠️ ROW_NUMBER vs RANK vs DENSE_RANK

```
ROW_NUMBER  — always unique, no ties:      1, 2, 3, 4
RANK        — ties share, next skips:      1, 2, 2, 4
DENSE_RANK  — ties share, no skip:         1, 2, 2, 3
```

Use `ROW_NUMBER` when you want exactly one "first" record per user.

## Customer segmentation queries

### Full RFM segmentation

```sql
WITH rfm_base AS (
    SELECT
        user_id,
        MAX(created_at) AS last_purchase,
        COUNT(order_id) AS frequency,
        SUM(amount)     AS monetary
    FROM orders
    WHERE status = 'completed'
    GROUP BY user_id
),
rfm_scored AS (
    SELECT
        user_id,
        DATEDIFF('day', last_purchase, CURRENT_DATE) AS recency_days,
        frequency,
        monetary,
        NTILE(5) OVER (ORDER BY last_purchase DESC) AS r_score,
        NTILE(5) OVER (ORDER BY frequency ASC)      AS f_score,
        NTILE(5) OVER (ORDER BY monetary ASC)       AS m_score
    FROM rfm_base
)
SELECT
    user_id,
    r_score, f_score, m_score,
    (r_score + f_score + m_score) AS total_rfm_score,
    CASE
        WHEN r_score >= 4 AND f_score >= 4 THEN 'Champions'
        WHEN r_score >= 3 AND f_score >= 3 THEN 'Loyal Customers'
        WHEN r_score >= 4 AND f_score <= 2 THEN 'New Customers'
        WHEN r_score >= 3 AND f_score <= 2 THEN 'Promising'
        WHEN r_score <= 2 AND f_score >= 3 THEN 'At Risk'
        WHEN r_score = 1  AND f_score >= 4 THEN 'Cant Lose Them'
        WHEN r_score = 1                   THEN 'Lost / Churned'
        ELSE                                    'Potential Loyalist'
    END AS rfm_segment
FROM rfm_scored;
```

### Winback audience (lapsed active users)

```sql
WITH last_activity AS (
    SELECT
        user_id,
        MAX(event_time) AS last_event_time
    FROM user_events
    WHERE event_name IN ('app_open', 'purchase', 'page_view')
    GROUP BY user_id
)
SELECT
    u.user_id,
    u.email,
    u.signup_date,
    la.last_event_time,
    DATEDIFF('day', la.last_event_time, CURRENT_DATE) AS days_inactive
FROM users u
INNER JOIN last_activity la ON u.user_id = la.user_id
WHERE
    DATEDIFF('day', la.last_event_time, CURRENT_DATE) BETWEEN 45 AND 90
    AND u.status = 'active'
    AND u.unsubscribed = FALSE
ORDER BY days_inactive DESC;
```

### Never purchased (first-purchase campaign)

```sql
SELECT
    u.user_id,
    u.email,
    u.signup_date,
    DATEDIFF('day', u.signup_date, CURRENT_DATE) AS days_since_signup
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id AND o.status = 'completed'
WHERE
    o.order_id IS NULL
    AND u.status = 'active'
    AND u.unsubscribed = FALSE
    AND u.signup_date >= DATEADD('day', -60, CURRENT_DATE)
ORDER BY days_since_signup DESC;
```

## Funnel & conversion analysis

### Signup → purchase funnel

```sql
WITH funnel AS (
    SELECT
        user_id,
        MAX(CASE WHEN event_name = 'signup_completed'   THEN 1 ELSE 0 END) AS did_signup,
        MAX(CASE WHEN event_name = 'email_verified'     THEN 1 ELSE 0 END) AS did_verify,
        MAX(CASE WHEN event_name = 'add_to_cart'        THEN 1 ELSE 0 END) AS did_cart,
        MAX(CASE WHEN event_name = 'purchase_completed' THEN 1 ELSE 0 END) AS did_purchase
    FROM user_events
    WHERE event_time >= DATEADD('day', -30, CURRENT_DATE)
    GROUP BY user_id
)
SELECT
    SUM(did_signup)   AS step1_signup,
    SUM(did_verify)   AS step2_verified,
    SUM(did_cart)     AS step3_added_to_cart,
    SUM(did_purchase) AS step4_purchased,
    ROUND(SUM(did_purchase) * 100.0 / NULLIF(SUM(did_signup), 0), 2) AS overall_cvr_pct,
    ROUND(SUM(did_verify)   * 100.0 / NULLIF(SUM(did_signup), 0), 2) AS verify_rate_pct,
    ROUND(SUM(did_purchase) * 100.0 / NULLIF(SUM(did_cart),   0), 2) AS cart_to_purchase_pct
FROM funnel;
```

### Abandoned cart audience

```sql
WITH carted AS (
    SELECT DISTINCT user_id
    FROM user_events
    WHERE event_name = 'add_to_cart'
      AND event_time >= DATEADD('day', -7, CURRENT_DATE)
),
purchased AS (
    SELECT DISTINCT user_id
    FROM user_events
    WHERE event_name = 'purchase_completed'
      AND event_time >= DATEADD('day', -7, CURRENT_DATE)
)
SELECT u.user_id, u.email
FROM users u
INNER JOIN carted c   ON u.user_id = c.user_id
LEFT JOIN purchased p ON u.user_id = p.user_id
WHERE
    p.user_id IS NULL
    AND u.unsubscribed = FALSE;
```

### Time to first purchase

```sql
SELECT
    DATEDIFF('day', u.signup_date, o.first_purchase_date) AS days_to_first_purchase,
    COUNT(*)                                              AS user_count
FROM users u
JOIN (
    SELECT user_id, MIN(created_at) AS first_purchase_date
    FROM orders
    WHERE status = 'completed'
    GROUP BY user_id
) o ON u.user_id = o.user_id
GROUP BY 1
ORDER BY 1;
```

This one is directly actionable: if most users convert within 3 days, your onboarding email delay should be 3 days, not 7.

## Cohort & retention analysis

A cohort is a group of users sharing a starting point — usually signup month. Retention measures how many came back.

### Monthly cohort retention matrix

```sql
WITH cohorts AS (
    SELECT
        user_id,
        DATE_TRUNC('month', signup_date) AS cohort_month
    FROM users
),
activity AS (
    SELECT
        user_id,
        DATE_TRUNC('month', event_time) AS activity_month
    FROM user_events
    WHERE event_name = 'app_open'
    GROUP BY 1, 2
),
joined AS (
    SELECT
        c.cohort_month,
        a.activity_month,
        DATEDIFF('month', c.cohort_month, a.activity_month) AS months_after_signup,
        COUNT(DISTINCT c.user_id) AS active_users
    FROM cohorts c
    INNER JOIN activity a ON c.user_id = a.user_id
    GROUP BY 1, 2, 3
)
SELECT
    cohort_month,
    months_after_signup,
    active_users,
    FIRST_VALUE(active_users) OVER (
        PARTITION BY cohort_month ORDER BY months_after_signup
    ) AS cohort_size,
    ROUND(
        active_users * 100.0
        / FIRST_VALUE(active_users) OVER (
            PARTITION BY cohort_month ORDER BY months_after_signup
        )
    , 1) AS retention_pct
FROM joined
ORDER BY cohort_month, months_after_signup;
```

### D1 / D7 / D30 retention

```sql
WITH base AS (
    SELECT user_id, signup_date
    FROM users
    WHERE signup_date BETWEEN
        DATEADD('day', -60, CURRENT_DATE) AND DATEADD('day', -31, CURRENT_DATE)
),
events AS (
    SELECT
        e.user_id,
        DATEDIFF('day', b.signup_date, e.event_time) AS day_number
    FROM user_events e
    INNER JOIN base b ON e.user_id = b.user_id
    WHERE e.event_name = 'app_open'
)
SELECT
    COUNT(DISTINCT b.user_id) AS total_users,
    COUNT(DISTINCT CASE WHEN e.day_number BETWEEN 0  AND 1  THEN e.user_id END) AS retained_d1,
    COUNT(DISTINCT CASE WHEN e.day_number BETWEEN 6  AND 8  THEN e.user_id END) AS retained_d7,
    COUNT(DISTINCT CASE WHEN e.day_number BETWEEN 29 AND 31 THEN e.user_id END) AS retained_d30,
    ROUND(COUNT(DISTINCT CASE WHEN e.day_number BETWEEN 6 AND 8 THEN e.user_id END)
          * 100.0 / NULLIF(COUNT(DISTINCT b.user_id), 0), 1) AS d7_retention_pct,
    ROUND(COUNT(DISTINCT CASE WHEN e.day_number BETWEEN 29 AND 31 THEN e.user_id END)
          * 100.0 / NULLIF(COUNT(DISTINCT b.user_id), 0), 1) AS d30_retention_pct
FROM base b
LEFT JOIN events e ON b.user_id = e.user_id;
```

## Campaign performance reporting

### Open / click / conversion report

```sql
SELECT
    campaign_name,
    COUNT(DISTINCT user_id) AS sends,
    COUNT(DISTINCT CASE WHEN event_name = 'email_open'    THEN user_id END) AS opens,
    COUNT(DISTINCT CASE WHEN event_name = 'email_click'   THEN user_id END) AS clicks,
    COUNT(DISTINCT CASE WHEN event_name = 'email_convert' THEN user_id END) AS conversions,
    ROUND(COUNT(DISTINCT CASE WHEN event_name = 'email_open' THEN user_id END)
          * 100.0 / NULLIF(COUNT(DISTINCT user_id), 0), 2) AS open_rate_pct,
    ROUND(COUNT(DISTINCT CASE WHEN event_name = 'email_click' THEN user_id END)
          * 100.0 / NULLIF(COUNT(DISTINCT CASE WHEN event_name = 'email_open' THEN user_id END), 0), 2)
          AS ctor_pct,
    ROUND(COUNT(DISTINCT CASE WHEN event_name = 'email_convert' THEN user_id END)
          * 100.0 / NULLIF(COUNT(DISTINCT user_id), 0), 2) AS cvr_pct
FROM campaign_sends
WHERE send_date >= DATEADD('day', -30, CURRENT_DATE)
GROUP BY campaign_name
ORDER BY sends DESC;
```

**CTOR** = clicks ÷ opens (quality of the content). **CVR** = conversions ÷ sends (overall effectiveness).

### A/B test variant comparison

```sql
SELECT
    variant_name,
    COUNT(DISTINCT user_id)                                               AS users_in_variant,
    SUM(CASE WHEN converted = TRUE THEN 1 ELSE 0 END)                     AS conversions,
    ROUND(AVG(CASE WHEN converted = TRUE THEN 1.0 ELSE 0.0 END) * 100, 2) AS cvr_pct,
    ROUND(AVG(revenue_attributed), 2)                                     AS avg_revenue_per_user,
    ROUND(SUM(revenue_attributed), 2)                                     AS total_revenue
FROM ab_test_results
WHERE experiment_id = 'exp_welcome_series_v2'
GROUP BY variant_name
ORDER BY cvr_pct DESC;
```

### Revenue attributed per campaign (last touch)

```sql
WITH campaign_clicks AS (
    SELECT
        user_id,
        campaign_name,
        MAX(event_time) AS last_click_time
    FROM campaign_sends
    WHERE event_name = 'email_click'
    GROUP BY user_id, campaign_name
),
purchases AS (
    SELECT
        user_id,
        SUM(amount)     AS revenue,
        MIN(created_at) AS purchase_time
    FROM orders
    WHERE status = 'completed'
    GROUP BY user_id
)
SELECT
    cc.campaign_name,
    COUNT(DISTINCT cc.user_id) AS clickers,
    COUNT(DISTINCT p.user_id)  AS converters,
    ROUND(SUM(p.revenue), 2)   AS attributed_revenue
FROM campaign_clicks cc
LEFT JOIN purchases p
    ON cc.user_id = p.user_id
    AND p.purchase_time BETWEEN cc.last_click_time AND DATEADD('day', 7, cc.last_click_time)
GROUP BY cc.campaign_name
ORDER BY attributed_revenue DESC;
```

## Hightouch model queries

How it works: you write a SQL query in Hightouch (a **Model**) → Hightouch runs it on a schedule against the warehouse → it diffs the result against the previous run → it syncs the changes to Braze.

**The SQL query IS the segment definition. The output columns become Braze attributes.**

### Sync user attributes to Braze

```sql
-- Output columns → Braze custom attributes.
-- The external_id column must match Braze's external_id exactly.
SELECT
    u.user_id                                        AS external_id,
    u.email,
    u.first_name,
    u.country,
    u.plan_type,
    COALESCE(o.total_orders, 0)                      AS total_orders,
    COALESCE(o.total_spend, 0)                       AS lifetime_value_usd,
    o.last_order_date,
    DATEDIFF('day', o.last_order_date, CURRENT_DATE) AS days_since_last_order,
    rfm.rfm_segment,
    CASE
        WHEN DATEDIFF('day', o.last_order_date, CURRENT_DATE) <= 30 THEN 'active'
        WHEN DATEDIFF('day', o.last_order_date, CURRENT_DATE) <= 90 THEN 'at_risk'
        ELSE 'churned'
    END AS engagement_status
FROM users u
LEFT JOIN (
    SELECT
        user_id,
        COUNT(*)        AS total_orders,
        SUM(amount)     AS total_spend,
        MAX(created_at) AS last_order_date
    FROM orders
    WHERE status = 'completed'
    GROUP BY user_id
) o ON u.user_id = o.user_id
LEFT JOIN rfm_scores rfm ON u.user_id = rfm.user_id
WHERE
    u.status = 'active'
    AND u.unsubscribed = FALSE;
```

### Audience sync — boolean flag for Canvas entry

```sql
-- Syncs is_lapsed_vip = TRUE for users who qualify.
-- The Braze Canvas uses this as its entry condition.
SELECT
    u.user_id AS external_id,
    TRUE      AS is_lapsed_vip
FROM users u
INNER JOIN (
    SELECT user_id
    FROM orders
    WHERE status = 'completed'
    GROUP BY user_id
    HAVING SUM(amount) > 500     -- VIP = lifetime spend > $500
) vip ON u.user_id = vip.user_id
WHERE
    DATEDIFF('day',
        (SELECT MAX(created_at) FROM orders o2 WHERE o2.user_id = u.user_id),
        CURRENT_DATE
    ) BETWEEN 60 AND 180
    AND u.unsubscribed = FALSE;
```

### Event sync — send a custom event to Braze

```sql
-- Fire 'milestone_reached' when a user places their 5th order.
WITH order_counts AS (
    SELECT
        user_id,
        COUNT(order_id) AS total_orders,
        MAX(created_at) AS latest_order_time
    FROM orders
    WHERE status = 'completed'
    GROUP BY user_id
)
SELECT
    user_id             AS external_id,
    latest_order_time   AS time,
    'milestone_reached' AS event_name,
    5                   AS orders_count
FROM order_counts
WHERE total_orders = 5;   -- exactly 5 — fire once
```

## Cheat sheet

### SQL execution order

```
1. FROM / JOIN
2. WHERE
3. GROUP BY
4. HAVING
5. SELECT
6. DISTINCT
7. ORDER BY
8. LIMIT
```

This is *why* you can't use a SELECT alias in a WHERE clause — WHERE runs before SELECT. Knowing the order means you can reason about these errors instead of memorising them.

### Window function syntax

```sql
FUNCTION_NAME() OVER (
    PARTITION BY col   -- reset the window per group
    ORDER BY col       -- order within the window
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW   -- optional frame
)
```

### NULL handling

| Situation | Use |
| --- | --- |
| Replace NULL with a default | `COALESCE(col, 0)` or `COALESCE(col, 'unknown')` |
| Avoid division by zero | `NULLIF(denominator, 0)` |
| Filter for NULLs | `WHERE col IS NULL` |
| Filter out NULLs | `WHERE col IS NOT NULL` |
| NULL in `NOT IN` | Avoid `NOT IN` — use `LEFT JOIN` + `IS NULL` |

### Snowflake-specific

```sql
DATEDIFF('day', start_col, end_col)
DATEADD('day', -30, CURRENT_DATE)
DATE_TRUNC('month', date_col)
CONVERT_TIMEZONE('UTC', 'America/New_York', ts_col)
IFF(condition, true_val, false_val)   -- shorthand for a simple CASE WHEN
ZEROIFNULL(col)                       -- shorthand for COALESCE(col, 0)
LISTAGG(col, ',') WITHIN GROUP (ORDER BY col)
QUALIFY ROW_NUMBER() OVER (...) = 1   -- filter window functions without a CTE
```

## Common mistakes

| Mistake | Why it's a problem | Fix |
| --- | --- | --- |
| `NOT IN` with a NULL-returning subquery | Any NULL makes the whole thing return no rows, silently | `LEFT JOIN ... WHERE col IS NULL` |
| `WHERE SUM(x) > 100` | WHERE runs before aggregation — errors | `HAVING SUM(x) > 100` |
| `COUNT(user_id)` instead of `COUNT(DISTINCT user_id)` | Counts duplicate rows, inflates numbers | Always `COUNT(DISTINCT user_id)` when counting people |
| Division without `NULLIF` | `x / 0` throws | `x / NULLIF(denominator, 0)` |
| SELECT alias in WHERE | WHERE runs first, the alias doesn't exist yet | Repeat the expression, or use a CTE |
| Joining without checking duplicates | Duplicate keys in the right table multiply rows | `SELECT user_id, COUNT(*) FROM table GROUP BY 1 HAVING COUNT(*) > 1` |
| Comparing timestamps to dates | `event_time = '2024-01-01'` misses rows — timestamps include time | `DATE(event_time) = '2024-01-01'`, or a `>=` / `<` range |
| Ignoring unsubscribed users | Emailing them breaks compliance | Always add `AND unsubscribed = FALSE` to audience queries |
| Timezone blindness | Events stored in UTC, report shows wrong hours | `CONVERT_TIMEZONE` before filtering by time of day |

That last-but-one row is the one that matters most in practice. A segmentation query that forgets `unsubscribed = FALSE` is not a bug you find in review — it's one you find after the send.

---

**Previous:** [03 — Amplitude](./03-amplitude.md) · **Next:** [05 — Snowflake & BigQuery](./05-warehouse.md) · [Back to all topics](../README.md)
