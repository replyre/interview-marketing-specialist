# The Interview Question Bank

Every question from all nine topics, with short answers. If you have one evening before an interview, read this file.

Answers are deliberately short — enough to recognise what's being asked and say something correct. The [full notes](./README.md) have the depth.

**Jump to:** [GTM](#gtm) · [Segment](#segment) · [Amplitude](#amplitude) · [SQL](#sql) · [Warehouses](#warehouses) · [Hightouch](#hightouch-etl--dbt) · [Braze](#braze) · [Liquid](#liquid) · [Alternatives](#tool-alternatives) · [The traps](#the-traps-that-catch-people)

---

## GTM

**What are the four core GTM concepts?**
Tags (what fires), Triggers (when it fires), Variables (dynamic values), and the Data Layer (the bridge between the site and GTM).

**What is the data layer and why does it matter?**
A JavaScript object on the page that passes information from the website into GTM. It's the heart of GTM — every custom trigger and variable ultimately reads from it.

**Why does GTM exist?**
It decouples tracking from engineering. Without it, every tracking change is a code change and a deploy. With it, a marketer publishes in minutes.

**How do GTM and Segment work together?**
GTM collects on the web and fires a Segment tag; Segment routes to Braze, Amplitude and the warehouse. You don't track directly from GTM into Braze — one event, everywhere.

**A tag is firing twice. What do you check?**
A duplicate trigger, or the same tag added twice. Preview Mode shows which tags fired, in what order, and what triggered them.

**A tag isn't firing at all. What do you check?**
Trigger condition wrong, or an event name mismatch between the `dataLayer.push` and the trigger.

**How do you connect a campaign to a web conversion?**
UTM parameters read as GTM URL Parameter variables, passed into the Segment track call. That ties CRM activity to on-site behaviour.

**What does data governance mean in GTM?**
Naming conventions, version control on every publish, trigger conditions so tags don't fire everywhere, testing in Preview before publishing, documentation, and removing unused tags.

---

## Segment

**What are the three core calls?**
`identify()` — who the user is. `track()` — what they did. `page()` — what page they viewed.

**What's the difference between an event and a trait?**
An event is an action (`order_placed`). A trait is a user property (`plan_type`). Events are things that happened; traits describe the person.

**What is schema enforcement?**
Segment can block or flag events that arrive missing a required field or with the wrong data type. Mentioning it signals a data quality mindset.

**What are computed traits?**
Auto-calculated user properties derived from events — `total_orders`, `total_spend`, `favourite_category`. Built in Segment Engage and synced to Braze as custom attributes automatically.

**How do you validate that tracking is working?**
The Segment Debugger — a live view of events arriving. Check schemas are correct, required properties are present, and events are reaching destinations. Validate before a campaign goes live, not after.

**Walk me through the full data pipeline.**
Segment collects → routes to Braze for campaigns and Snowflake for storage → dbt transforms the raw tables → Hightouch syncs computed attributes back to Braze → Liquid personalizes the message.

---

## Amplitude

**What are the five core chart types?**
Event Segmentation, Funnel Analysis, Retention, Cohort Analysis, User Journeys.

**How would you find where users drop off?**
Funnel Analysis — it shows conversion rates between steps and identifies the biggest drop.

**What's the difference between N-Day and unbounded retention?**
N-Day asks whether the user came back on *exactly* day N. Unbounded asks whether they came back on day N *or later*.

**What is DAU/MAU and what does it tell you?**
Stickiness — of all monthly users, how many come back daily. Below 10% is weak, 10–20% typical for e-commerce, 20–50% good, 50%+ exceptional.

**⚠️ Is MAU just DAU × 30?**
No. A user active 20 days in a month still counts once in MAU. This gets asked to check whether you actually understand the metric.

**How do you connect Amplitude to campaigns?**
Build a behavioural cohort in Amplitude, sync it to Braze as a segment, target it with a campaign, then measure the conversion back in Amplitude. That's the full loop.

**Best one-liner for the whole tool?**
"Amplitude tells you WHERE the problem is, Braze is HOW you fix it."

---

## SQL

**WHERE vs HAVING?**
`WHERE` filters rows *before* grouping. `HAVING` filters groups *after* aggregation. You can't use `WHERE` with `SUM()` or `COUNT()`.

**How do you find users who never did X?**
`LEFT JOIN` the other table and filter `WHERE right_table.col IS NULL`. This pattern comes up constantly in CRM work.

**ROW_NUMBER vs RANK vs DENSE_RANK?**
`ROW_NUMBER` is always unique (1,2,3,4). `RANK` shares ties and skips (1,2,2,4). `DENSE_RANK` shares ties without skipping (1,2,2,3). Use `ROW_NUMBER` when you want exactly one "first" record per user.

**What is a window function?**
It computes a value across a set of related rows *without* collapsing them the way `GROUP BY` does — every row keeps its identity.

**What's the SQL execution order?**
`FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT`. This is why a SELECT alias can't be used in a WHERE clause.

**⚠️ Why avoid `NOT IN` with a subquery?**
If the subquery returns even one NULL, the entire `NOT IN` returns no rows — silently, with no error. Use `LEFT JOIN ... IS NULL` instead.

**Are CTEs faster than subqueries?**
No. They're more readable. Snowflake's planner treats them similarly. A lot of candidates get this wrong in the other direction.

**How would you build an RFM segmentation?**
`NTILE(5)` over recency, frequency and monetary values to score each dimension 1–5, then `CASE WHEN` on the combined scores to name segments (Champions, At Risk, Lost).

**What's the one thing you must never forget in an audience query?**
`AND unsubscribed = FALSE`. Missing it isn't a bug you catch in review — it's one you catch after the send.

---

## Warehouses

**Snowflake vs BigQuery, in one line?**
Snowflake gives you more control and runs multi-cloud. BigQuery is fully serverless and lives in the Google ecosystem.

**What's unique about Snowflake's architecture?**
Compute and storage are completely separate — you scale them independently without touching the data.

**What is Time Travel?**
Querying a table as it existed at a past point in time. Default 1 day retention, up to 90 on Enterprise. Good for recovering data someone deleted.

**What is zero-copy cloning?**
An instant copy of a table or database with no storage duplication until you modify the clone. Ideal for testing a model against production data safely.

**What's the most important BigQuery concept?**
Partitioning. It splits a large table by date so queries scan only the relevant partition. You must filter on the partition column for it to take effect — creating one and not filtering on it buys nothing.

**Why does efficient SQL matter more in BigQuery?**
You pay per byte scanned ($5/TB on demand). A query scanning 500GB costs $2.50; the same query scanning 5GB costs 2.5¢.

**Where does dbt fit?**
On top of either warehouse. It handles the T in ETL — transforming raw tables into clean, modelled ones.

---

## Hightouch, ETL & dbt

**What is reverse ETL?**
Moving data *out* of the warehouse into business tools. The warehouse is the source, not the destination.

**What are the four Hightouch concepts?**
Source (the warehouse), Model (a SQL query defining the data), Destination (Braze, HubSpot), Sync (model + destination + config).

**⚠️ Upsert vs mirror?**
Upsert inserts new records and updates existing ones — the safe default. Mirror does that *and deletes records that dropped out of the query result*. If your SQL accidentally excludes users, mirror removes them from Braze.

**When is mirror the right choice?**
When you want the destination to exactly match the query — e.g. a churn-risk audience where users who recover should auto-exit.

**What are the three ways Hightouch syncs to Braze?**
User attributes, custom events, and audience sync (as a Braze segment or Canvas entry audience).

**What's the detail most people forget?**
Identifier mapping — `user_id` → Braze `external_id`. It's how Hightouch knows which profile to update.

**How do dbt and Hightouch work together?**
dbt owns transformation, Hightouch owns syncing. When a dbt run completes, Hightouch detects it and auto-triggers the sync. No duplicated SQL.

---

## Braze

**What are the four campaign delivery types?**
Scheduled, Action-Based, API-Triggered, Recurring Scheduled.

**⚠️ Action-Based vs API-Triggered?**
Action-Based: Braze detects the event internally, near real-time with slight delay. API-Triggered: your server fires the send, instant, and can pass `trigger_properties`. Transactional messages should always be API-Triggered.

**⚠️ Action Path vs Audience Path in a Canvas?**
Action Path waits for the user to *do* something within a time window. Audience Path evaluates who the user *is* and moves them immediately. Mixing them up breaks journeys.

**What function merges an anonymous profile with an identified one?**
`braze.changeUser('your_internal_user_id')`. **Never** pass an email — if the user changes it you create a duplicate profile.

**A Canvas is sending double messages. Why?**
Re-entry is set to "allow any time" and the user triggered the entry event twice. Fix it with a re-entry cooldown window.

**How does AND/OR logic work in segments?**
Filters *within* the same group are AND. Filters in *different* groups are OR. Getting it backwards can send to the wrong 500,000 people — always sanity-check segment size after building.

**What is a Segment Extension?**
A SQL-based audience built against your warehouse, for logic standard filters can't express. **Caveat:** it refreshes on a schedule, not in real time, so don't use it for instant behavioural triggers.

**⚠️ Custom Attribute vs Event Property?**
An attribute persists on the user profile and updates over time (`total_orders: 12`). A property is a frozen snapshot attached to one event instance (`order_id: 'ORD-789'`). Attributes are fully usable in segments; properties only via extensions.

**Frequency capping is hit and your campaign tries to send. What happens?**
Braze silently skips the user. No error — just lower send numbers. Transactional messages should be exempted via the campaign setting.

**⚠️ "Subscribed" vs "opted-in"?**
`subscribed` is the default — the user hasn't said yes or no. `opted_in` means they actively confirmed. In GDPR markets only send to `opted_in`; in the US `subscribed` is generally acceptable but `opted_in` is best practice.

**What is a Global Control Group?**
A platform-wide holdout (say 5%) receiving zero Braze messages, used to measure whether the *entire* messaging program drives incremental value. Different from a campaign-level holdout. Most candidates haven't heard of it.

**What is Braze Currents?**
Real-time export of all engagement events (sends, opens, clicks, bounces) into your warehouse. Without it you can't join Braze engagement data to purchase data for real attribution.

**What is permission priming?**
Showing an in-app message before triggering the OS push dialog. iOS gives you one chance — if the user declines you can never ask again on that device. Priming is reported to lift opt-in roughly 2–3×.

**How do you update 500,000 user attributes?**
The `/users/track` API with batching (max 75 per call), or Hightouch, which batches automatically from the warehouse. Never manually.

**How does Braze bill, and how do you control cost?**
By Data Points — each custom attribute *update* costs one. Reading in Liquid, sending, and logging sessions are free. Control it by syncing only changed attributes, filtering on `updated_at`.

**Walk me through your pre-launch QA process.**
Preview with edge-case users (missing attributes, null names) → check segment size matches expectations → send to an internal test group → verify delivery settings → confirm the conversion event is defined → final review and launch.

**A win-back Canvas might discount a user who already bought. How do you prevent it?**
Add an Exception Event — "user made a purchase" → exit the Canvas immediately.

**Email open rates dropped 40% in two weeks. Investigate.**
Deliverability (spam score, IP reputation, bounces), subject line changes, segment changes, send time changes, whether it's iOS-specific (Apple MPP inflates opens, so a change there looks like a drop), global vs isolated to one audience, and any unsubscribe spike.

---

## Liquid

**⚠️ What's the most-asked Braze-Liquid question?**
`event_properties` vs `canvas_entry_properties`. Event properties work **only in step 1** of a Canvas. Canvas entry properties work across **all** steps.

**What's the one habit that prevents broken messages?**
`| default: "fallback"` on every user attribute. Nulls don't error — they render as nothing, and the email goes out saying "Hi ,".

**What does `abort_message` do?**
Silently cancels the send when data is missing or the user doesn't qualify. The reason appears only in Braze logs.

**What happens if a Connected Content call fails and you haven't set an abort?**
The message sends anyway, with blank or broken content where the dynamic data should be. Always guard with a status-code check.

**When would you use `case/when` over `elsif`?**
When checking one variable against many values — language-based greetings are the classic example.

**What are Content Blocks?**
Reusable Liquid snippets stored once in Braze. Change the footer in one place, all fifty campaigns update. It's the answer to "how do you maintain consistency at scale?"

**What's the power combo for arrays?**
`where` + `map` — filter the list by a property, then extract just the field you need, without writing a loop.

**Where does Liquid work?**
Subject lines, push, in-app, and email body. Mention all four — most people only think of the body.

---

## Tool alternatives

**"Have you used [tool I haven't used]?"**
Never just say no. Bridge: *"I haven't used X directly, but I have hands-on experience with Y, which is very similar in concept — both use [shared concept]. I'm confident I could get up to speed quickly."* Don't claim experience you don't have; the bridge is both the honest answer and the stronger one.

**The mappings worth memorising:**

| If they ask about | You say you've used | How close |
| --- | --- | --- |
| MoEngage / Clevertap / WebEngage | Braze | 85–90% |
| Rudderstack | Segment | 95% |
| Mixpanel | Amplitude | 95% |
| Census | Hightouch | 95% |
| Adobe Launch | GTM | 85% |
| Redshift | Snowflake / BigQuery | 85–90% |
| Dataform | dbt | 90% |

---

## The traps that catch people

The questions above that are designed to catch you out, in one place:

1. **MAU ≠ DAU × 30.** Same user, 20 active days, still one MAU.
2. **`WHERE` can't filter an aggregate.** That's `HAVING`.
3. **`NOT IN` with NULLs returns nothing** — silently, no error.
4. **CTEs aren't faster than subqueries.** They're more readable.
5. **Mirror sync deletes.** Exclude a user from your SQL by accident and they're gone from Braze.
6. **Action Path waits. Audience Path doesn't.**
7. **Never use email as the Braze user ID.**
8. **Segment Extensions refresh on a schedule**, so they're wrong for instant triggers.
9. **Frequency capping fails silently.** Lower send numbers, no error.
10. **`event_properties` dies after Canvas step 1.**
11. **Connected Content without an abort sends a broken message**, it doesn't cancel.
12. **A partitioned table you don't filter by partition** scans everything anyway.

---

**[← Back to the notes](./README.md)**

Spotted a wrong answer, or got asked something that isn't here? [Open an issue](https://github.com/replyre/interview-marketing-specialist/issues) — this file gets better the more people add to it.
