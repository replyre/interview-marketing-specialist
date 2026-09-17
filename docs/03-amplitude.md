# Amplitude

**Stage: Understand.** Segment routes the event here. Amplitude is where you find out what the event actually means — where people drop off, who comes back, and why.

> **One line to remember:** Amplitude is a CCTV system for your product — every user action is recorded, and you can analyse patterns across millions of users.

📄 [Download the PDF](../pdf/amplitude.pdf)

---

## Contents

1. [What Amplitude is](#what-amplitude-is)
2. [Why it exists](#why-it-exists)
3. [Core concepts](#core-concepts)
4. [The 5 core charts](#the-5-core-charts)
5. [Key metrics — DAU, MAU, stickiness](#key-metrics--dau-mau-stickiness)
6. [Dashboards](#dashboards)
7. [Amplitude cohorts → Braze](#amplitude-cohorts--braze)
8. [Real use cases](#real-use-cases)
9. [Interview points](#interview-points)

---

## What Amplitude is

Amplitude is a product analytics tool. It tells you how users behave inside your product — what they do, where they drop off, who retains, and why.

```
User actions on app
        ↓  tracked as events
        ↓  Amplitude analyses
        ↓
Funnels / Retention / Cohorts / Journeys
```

## Why it exists

Without it you're guessing why users churn or convert. With it you can:

- See exactly where users drop off in a flow
- Know which users retain vs churn
- Find which features drive conversion
- Build audiences based on behaviour and sync them to Braze

## Core concepts

**Events = what users DO. User properties = who they ARE. Cohorts = groups defined by behaviour.** Everything else is built on those three.

| Concept | What it is | Example |
| --- | --- | --- |
| **Events** | User actions tracked | `order_placed`, `button_clicked` |
| **Event properties** | Details about the event | `price`, `category`, `device` |
| **User properties** | Attributes of the user | `plan`, `city`, `tier` |
| **Charts** | Ways to visualise data | Funnel, Retention, Segmentation |
| **Cohorts** | Groups defined by behaviour | Users who placed 3+ orders |
| **Segments** | Filters to narrow users | Users on iOS in Mumbai |

## The 5 core charts

Worth memorising all five and when to use each. "How would you analyse X?" is a standard interview question, and a good answer maps straight onto one of these.

### 1. Event Segmentation — what are users doing?

The most basic chart. How often an event happens over time.

```
Chart: Event Segmentation
Event: "Order Placed"
Group by: Device Type
Time: Last 30 days
→ Daily order volume, broken down by mobile vs desktop
```

**Use when:** tracking how many users placed an order today, checking whether a new feature is being used, comparing event volume before and after a release.

### 2. Funnel Analysis — where are users dropping off?

Conversion rates between a series of steps.

```
Step 1: App Opened        → 100,000 users
Step 2: Product Viewed    →  60,000 users  (60% conversion)
Step 3: Add to Cart       →  25,000 users  (42% conversion)  ← the drop
Step 4: Checkout Started  →  15,000 users  (60% conversion)
Step 5: Order Placed      →   8,000 users  (53% conversion)

Overall conversion: 8%
Biggest drop: Product Viewed → Add to Cart
```

**Use when:** finding where users abandon a flow, measuring checkout or onboarding conversion, identifying which step needs a campaign intervention.

**CRM use:** users who did "Add to Cart" but not "Order Placed" in the last 24 hours → abandoned cart campaign in Braze.

### 3. Retention Analysis — are users coming back?

What percentage of users return after their first action.

```
Day 0:   100%  (all users who signed up)
Day 1:    45%  came back
Day 7:    28%  came back
Day 14:   20%  came back
Day 30:   12%  came back
```

| Type | What it means |
| --- | --- |
| **N-Day retention** | Did the user come back on *exactly* day N? |
| **Unbounded retention** | Did the user come back on day N *or later*? |

**Use when:** measuring whether onboarding works, comparing retention across cohorts, finding the "aha moment" that drives retention.

**CRM use:** Day 7 retention dropping → Day 3 re-engagement push, Day 5 "here's what you're missing" email.

### 4. Cohort Analysis — comparing groups

A cohort is a group of users defined by something they did or a property they have. Compare how different cohorts behave over time.

```
Cohort A: Users who signed up in January
Cohort B: Users who signed up in February
→ Did the February onboarding changes improve retention?
```

Behavioural cohorts are the more interesting version:

```
Cohort: Users who used "Search" in their first 7 days
→ Do they retain better than users who didn't?
→ If yes, push new users toward Search early.
```

**Use when:** comparing the impact of product changes across signup months, finding what power users do differently, identifying behaviour that predicts retention or churn.

**CRM use:** take high-value users (`total_spend > 10,000`), find what they did in their first 30 days, then replicate that behaviour through an onboarding Canvas.

### 5. User Journeys — what paths do users take?

The actual sequence of events users follow, including paths you never designed.

```
After "Sign Up":
  40% → Complete Profile → Browse → Purchase
  25% → Browse → Add to Cart → Abandon        ⚠️
  20% → Complete Profile → Abandon            ⚠️
  15% → Directly Abandon                      ⚠️
```

**Use when:** discovering unexpected paths, finding where users go after a key event, understanding what leads to conversion vs churn.

You *assume* users follow your designed flow. Journeys shows the reality.

## Key metrics — DAU, MAU, stickiness

**DAU** — unique users active on a single day. *Monday: 8,500 users opened the app → DAU = 8,500.*

**MAU** — unique users active at least once in a month. *January: 85,000 unique users → MAU = 85,000.*

> ⚠️ MAU ≠ DAU × 30. A user active 20 days still counts once in MAU. This trips people up in interviews.

**DAU/MAU — stickiness.** Out of all monthly users, how many come back daily?

```
Stickiness % = DAU / MAU × 100

DAU = 10,000 | MAU = 50,000
Stickiness = 10,000 / 50,000 × 100 = 20%
```

| Ratio | What it means |
| --- | --- |
| Below 10% | Low — users rarely return |
| 10–20% | Average — typical e-commerce |
| 20–50% | Good — users forming a habit |
| 50%+ | Excellent — WhatsApp / Instagram level |

| Metric | What it means |
| --- | --- |
| Conversion rate | % completing a funnel step |
| Drop-off rate | % leaving at a funnel step |
| D1 / D7 / D30 retention | % returning after 1, 7, 30 days |
| Churn rate | % of users who stopped using the product |
| LTV | Lifetime value of a user |

**Turning the metric into an action:**

| Situation | What you do |
| --- | --- |
| DAU/MAU dropping | Retention weakening → launch a re-engagement Canvas |
| DAU/MAU low for new users | Onboarding failing → improve D1–D7 lifecycle campaigns |
| DAU/MAU high for a cohort | Find what they did → replicate it via campaigns |

## Dashboards

Dashboards combine multiple charts into one view for monitoring KPIs. A CRM performance dashboard:

```
Daily active users          (Event Segmentation)
Checkout funnel             (Funnel Analysis)
Day 7 / Day 30 retention    (Retention Chart)
Campaign-influenced orders  (Event Segmentation)
Cohort comparison           (Cohort Analysis)
```

## Amplitude cohorts → Braze

This is the most powerful combination in the stack: build a behavioural audience in Amplitude → sync it to Braze → run the campaign → measure the impact back in Amplitude.

```
Amplitude cohort defined
      ↓
Amplitude → Braze integration enabled
      ↓
Cohort syncs as a Braze segment (scheduled or real-time)
      ↓
Braze campaign targets that segment
      ↓
Track conversion back in Amplitude
```

```
Cohort: "Users who viewed 3+ products but never purchased"
→ Sync to Braze
→ Trigger a first-purchase incentive campaign
→ Offer 10% off to convert them
→ Measure the conversion rate back in Amplitude
```

## Real use cases

### 1. Find the drop-off, fix it with Braze

**Analyse the funnel:**

```
Add to Cart → Checkout Started:  60%
Checkout Started → Payment Page: 45%  ⚠️
Payment Page → Order Placed:     30%  ← biggest drop
```

**Investigate — segment by device:**

```
Mobile:  20% conversion on payment page
Desktop: 55% conversion on payment page
→ Mobile payment UX is broken
```

**Fix with Braze while engineering works on the UX:**

```liquid
{% if event_properties.${checkout_device} == "mobile" %}
  Having trouble checking out? Try on desktop,
  or call us and we'll place the order for you.
{% else %}
  Complete your order — items are selling fast.
{% endif %}
```

This is the answer worth having ready: analytics found it, CRM contained it, engineering fixed it.

### 2. Retention improvement Canvas

```
Users who complete profile in first 3 days → D30 retention: 45%
Users who don't                            → D30 retention: 12%
```

Build the Canvas:

```
Day 1: Push   — "Complete your profile, get 50 bonus points"
Day 2: Email  — the benefits of a complete profile
Day 3: In-App — "You're one step away from unlocking rewards"
```

### 3. Cohort → Braze campaign

```
Cohort "Power Users" = placed 5+ orders AND used search in last 30 days
```

```liquid
Hey {{ ${first_name} }}, you're one of our most loyal customers.
As a thank you, here's early access to our
{{ custom_attribute.${favourite_category} }} sale — 24hrs before everyone else.
```

### 4. Measuring campaign impact back in Amplitude

After running a Braze re-engagement campaign:

```
Event Segmentation
Event:  "App Opened"
Filter: Users in "Re-engagement Cohort"
Time:   Campaign send date → +7 days

→ Did DAU increase for this cohort after the campaign?
→ Did they move further down the funnel?
→ What % converted to purchase?
```

## Interview points

The single best line: **"Amplitude tells you WHERE the problem is, Braze is HOW you fix it."** It shows you connect analytics to action, which is the actual job.

- Know all five chart types and when to use each.
- Mention cohort → Braze sync — it shows you connect insight to campaign.
- Talk about DAU/MAU stickiness and how it informs lifecycle strategy.
- Mention measuring campaign impact back in Amplitude — that closes the loop.
- Retention analysis feeds directly into lifecycle campaign strategy. Say so.
- A concrete example: "I used Amplitude funnels to find mobile checkout drop-off at 30%, then built a Braze campaign targeting those users."

### Quick revision

| Topic | Key point |
| --- | --- |
| Amplitude | Product analytics — understand user behaviour |
| Event Segmentation | How often events happen over time |
| Funnel Analysis | Conversion rates; find the biggest drop-off |
| Retention | % of users returning — D1, D7, D30 |
| Cohort Analysis | Compare behaviour across user groups |
| User Journeys | The actual paths users take |
| DAU | Unique users active in a single day |
| MAU | Unique users active in a month |
| DAU/MAU | Stickiness — habit formation indicator |
| Cohort → Braze | Sync behavioural audiences into campaigns |
| Full loop | Amplitude insight → Braze campaign → measure back in Amplitude |

---

**Previous:** [02 — Segment CDP](./02-segment.md) · **Next:** [04 — SQL](./04-sql.md) · [Back to all topics](../README.md)
