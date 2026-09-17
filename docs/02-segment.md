# Segment CDP

**Stage: Unify.** GTM collects the event. Segment is what decides where it goes — and makes sure every tool gets the same version of it.

> **One line to remember:** Segment is a central hub that collects user data from all sources and routes it to all destinations.

📄 [Download the PDF](../pdf/segment-cdp.pdf)

---

## Contents

1. [What Segment is](#what-segment-is)
2. [Why it exists](#why-it-exists)
3. [Core concepts](#core-concepts)
4. [The 3 core calls](#the-3-core-calls)
5. [Event schema](#event-schema)
6. [Segment → Braze](#segment--braze)
7. [Segment → Snowflake (the full loop)](#segment--snowflake-the-full-loop)
8. [Sources and destinations](#sources-and-destinations)
9. [Segment Engage — audiences & computed traits](#segment-engage--audiences--computed-traits)
10. [The Debugger](#the-debugger)
11. [Real use cases](#real-use-cases)
12. [Data governance](#data-governance)
13. [Interview points](#interview-points)

---

## What Segment is

Segment is a Customer Data Platform (CDP). It acts as a single tracking layer between your product and every marketing and analytics tool you use.

```
Your App / Website / Backend
        ↓  Segment collects events
        ↓  routes to →  Braze / Amplitude / Snowflake / HubSpot
```

**The analogy:** Segment is a post office. Your app sends one package (an event) to Segment, and Segment delivers copies to every tool that needs it — all at once.

## Why it exists

**Without Segment**, every tool needs its own tracking code:

```js
braze.track("Order Placed")
amplitude.track("Order Placed")
hubspot.track("Order Placed")
mixpanel.track("Order Placed")
// Adding a new tool = more engineering work, every time
```

**With Segment**, you instrument once:

```js
analytics.track("Order Placed", { order_id: "123", value: 999 })
// Segment forwards to Braze, Amplitude, Snowflake, and anything else you connect
```

Track once, send everywhere. That's the whole pitch.

## Core concepts

The building block is: **Source → Event/Trait → Segment → Destination.**

| Concept | What it is | Example |
| --- | --- | --- |
| **Source** | Where data comes from | Website, iOS app, backend |
| **Destination** | Where data goes | Braze, Amplitude, Snowflake |
| **Events** | User actions tracked | `order_placed`, `button_clicked` |
| **Traits** | User properties | `name`, `email`, `plan_type` |
| **Connections** | Link a source to a destination | App events → Braze |

## The 3 core calls

These three are the foundation. **`identify` = who. `track` = what they did. `page` = where they went.**

### `identify()` — who is the user?

Sends user profile info and updates traits on the user profile.

```js
analytics.identify("user_123", {
  name: "Rahul Sharma",
  email: "rahul@example.com",
  plan: "premium",
  city: "Mumbai",
  age: 28
})
```

- **In Braze** → updates user attributes / custom attributes
- **In Amplitude** → updates user properties

### `track()` — what did the user do?

Sends an event with optional properties.

```js
analytics.track("Order Placed", {
  order_id: "ORD-456",
  product_name: "Running Shoes",
  price: 2999,
  category: "Footwear",
  currency: "INR"
})
```

- **In Braze** → triggers campaigns and Canvases based on this event
- **In Amplitude** → shows up in funnels and event analysis
- **In Snowflake** → stored as a row in the events table

### `page()` — what page did they visit?

```js
analytics.page("Product Page", {
  product_id: "PROD-789",
  product_name: "Running Shoes",
  url: "https://app.com/products/running-shoes"
})
```

| Call | Purpose | Example |
| --- | --- | --- |
| `identify` | Who the user is | Update name, email, plan |
| `track` | What the user did | Order placed, button clicked |
| `page` | What page they viewed | Product page, checkout page |

## Event schema

A schema defines the structure and rules for an event — required fields, data types, allowed values.

```json
{
  "order_id":     { "type": "string",  "required": true  },
  "product_name": { "type": "string",  "required": true  },
  "price":        { "type": "number",  "required": true  },
  "category":     { "type": "string",  "required": false },
  "currency":     { "type": "string",  "required": true  }
}
```

**Schema enforcement** is the part worth mentioning. If an event arrives missing a required field, or with the wrong data type, Segment can block or flag it automatically.

```
Event received: "Order Placed"
    order_id: "ORD-456"    (string   — valid)
    price: 2999            (number   — valid)
    currency: missing      (required — schema violation)
```

## Segment → Braze

Segment sends events to Braze as **Custom Events**. Those can then trigger campaigns and Canvases, and be read in Liquid via `event_properties`.

```
User places order on app
      ↓
analytics.track("Order Placed", { order_id, price, product })
      ↓
Segment receives the event
      ↓
Segment forwards to Braze as a Custom Event
      ↓
Braze triggers the "Order Placed" campaign / Canvas
      ↓
Liquid uses {{ event_properties.${order_id} }}
```

## Segment → Snowflake (the full loop)

This is the pipeline worth memorising — it's the answer to most "how does your stack fit together?" questions.

```
All events tracked via Segment
      ↓
Segment stores raw events in Snowflake
      ↓
dbt transforms raw events into clean tables
      ↓
Hightouch syncs back to Braze as custom attributes
      ↓
Liquid personalizes campaigns
```

## Sources and destinations

| Source | Type |
| --- | --- |
| Website | JavaScript SDK |
| iOS / Android app | Mobile SDK |
| Backend server | Node, Python, Ruby SDK |
| Cloud sources | Salesforce, Stripe, Zendesk |

| Destination | What it receives |
| --- | --- |
| Braze | Events + user traits |
| Amplitude | Events for analytics |
| Snowflake / BigQuery | All raw events |
| HubSpot | User traits / CRM data |
| Google Analytics | Page views + events |
| Intercom | User traits for support |

## Segment Engage — audiences & computed traits

Engage (formerly Personas) is the advanced layer. **Computed traits** auto-calculate user properties from events; **audiences** auto-build segments. Both sync to Braze automatically.

**Computed traits:**

```
total_orders        = COUNT of "Order Placed" events
last_purchase_date  = LAST timestamp of "Order Placed"
favourite_category  = MOST FREQUENT category in "Order Placed"
total_spend         = SUM of price in "Order Placed"
```

These arrive in Braze as custom attributes without you doing anything.

**Audiences:**

```
"High Value Users"  → total_spend > 10000 AND total_orders > 5
"Churned Users"     → last_purchase_date < 60 days ago
"Cart Abandoners"   → did "Add to Cart" but NOT "Order Placed" in last 24hrs
```

These sync directly to Braze as segments or Canvas audiences.

## The Debugger

Segment has a live Debugger showing events flowing in real time. Use it to:

- Validate event schemas are correct
- Check required properties are present
- Confirm events are reaching destinations
- Debug missing or malformed events

```
identify  — user_123 — plan: premium
track     — Order Placed — order_id: ORD-456, price: 2999
track     — Order Placed — currency: MISSING (schema violation)
```

Validate here before a campaign goes live, not after.

## Real use cases

### 1. Full checkout tracking setup

**Scenario:** new checkout flow — track the events, trigger the Braze campaigns.

**Step 1 — define the event schema**

```
checkout_started   { cart_value, item_count }
payment_failed     { error_code, cart_value }
order_placed       { order_id, cart_value, items[] }
```

**Step 2 — engineering implements**

```js
analytics.track("Checkout Started", { cart_value: 4500, item_count: 3 })
analytics.track("Payment Failed",   { error_code: "CARD_DECLINED", cart_value: 4500 })
analytics.track("Order Placed",     { order_id: "ORD-789", cart_value: 4500 })
```

**Step 3 — route to Braze**: connect source → Braze destination. All three events are now available in Braze.

**Step 4 — build the campaigns**

```
checkout_started → abandoned checkout Canvas after 1hr
payment_failed   → payment retry push notification
order_placed     → order confirmation email
```

### 2. Sync user traits to Braze

```js
// When a user upgrades plan
analytics.identify("user_123", {
  plan: "premium",
  upgrade_date: "2024-03-14",
  billing_cycle: "annual"
})
```

Mapped in Segment → Braze:

```
plan          →  custom_attribute.subscription_plan
upgrade_date  →  custom_attribute.upgrade_date
billing_cycle →  custom_attribute.billing_cycle
```

Used in Braze Liquid:

```liquid
{% if custom_attribute.${subscription_plan} == "premium" %}
  Welcome to Premium — here's your exclusive benefit.
{% endif %}
```

### 3. Computed trait → Braze → Liquid

Segment Engage computes `favourite_category` as the most frequent category in "Order Placed" events, and syncs it to Braze as `custom_attribute.favourite_category = "Footwear"`.

```liquid
We know you love {{ custom_attribute.${favourite_category} }}.
Here's 20% off your next {{ custom_attribute.${favourite_category} }} purchase.
```

## Data governance

| Responsibility | What it means |
| --- | --- |
| Tracking documentation | Maintain a doc of all events, properties and their meanings |
| Schema validation | Ensure events match the schema defined in Segment |
| Data flow monitoring | Check events reach Braze / Amplitude correctly |
| Engineering collaboration | Raise issues when events are missing or malformed |
| Data hygiene | Remove duplicate and outdated events and traits |

Governance appears in most job descriptions for these roles, and it's the part candidates skip. Don't.

## Interview points

- "Segment is a single tracking layer — instrument once, route to any tool."
- Know all three core calls and when to use each. This gets asked directly.
- Mention **schema enforcement** — it signals a data quality mindset.
- Mention **Engage computed traits syncing to Braze** — that's past-beginner knowledge.
- Say the full loop confidently: Segment → Snowflake → dbt → Hightouch → Braze → Liquid.
- Mention tracking documentation and data governance.
- A concrete example: "We defined event schemas in Segment, validated them via the Debugger, routed to Braze for campaign triggers and to Snowflake for analytics — all from one tracking call."

### Quick revision

| Topic | Key point |
| --- | --- |
| Segment | Central hub — collect once, route everywhere |
| `identify()` | Who the user is — traits / attributes |
| `track()` | What the user did — events with properties |
| `page()` | What page they viewed |
| Schema | Structure and rules for each event |
| Schema enforcement | Block or flag events that violate the schema |
| Engage / Personas | Build audiences and computed traits in Segment |
| Computed traits | Auto-calculated user properties from events |
| Destinations | Braze, Amplitude, Snowflake, HubSpot, etc. |
| Debugger | Real-time event validation |
| Data governance | Tracking docs, schema validation, monitoring |

### The full pipeline

```
User action on app
      ↓
Segment tracks the event (track / identify)
      ↓
Routes to Braze (campaigns) + Snowflake (storage)
      ↓
dbt transforms the Snowflake data
      ↓
Hightouch syncs back to Braze as custom attributes
      ↓
Liquid uses those attributes for personalization
      ↓
Personalized campaign sent
```

---

**Previous:** [01 — Google Tag Manager](./01-gtm.md) · **Next:** [03 — Amplitude](./03-amplitude.md) · [Back to all topics](../README.md)
