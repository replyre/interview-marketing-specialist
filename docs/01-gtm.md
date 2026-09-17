# Google Tag Manager

**Stage: Collect.** GTM is where a user action on your website becomes an event the rest of the stack can use.

> **One line to remember:** GTM is a remote control for your website's tracking. Instead of asking engineering every time, you manage all tracking from one dashboard.

📄 [Download the PDF](../pdf/gtm.pdf)

---

## Contents

1. [What GTM is](#what-gtm-is)
2. [Why it exists](#why-it-exists)
3. [The Big 4](#the-big-4)
4. [The container](#the-container)
5. [How it works, step by step](#how-it-works-step-by-step)
6. [Setting up a tag — full example](#setting-up-a-tag--full-example)
7. [Preview mode and debugging](#preview-mode-and-debugging)
8. [Common tags and triggers](#common-tags-and-triggers)
9. [GTM + Segment — the key pattern](#gtm--segment--the-key-pattern)
10. [Real use cases](#real-use-cases)
11. [Data governance](#data-governance)
12. [Interview points](#interview-points)

---

## What GTM is

Google Tag Manager is a tag management system. It lets you add, manage and fire tracking code (tags) on a website or app without touching the codebase every time.

```
Website / App
      ↓  GTM container installed once by engineering
      ↓  All tracking managed from the GTM dashboard
      ↓
GA4 / Segment / Braze / Meta Pixel — all in one place
```

## Why it exists

**Without GTM:** Marketing asks for GA4 on the checkout page. An engineer writes code, deploys, two weeks pass. Marketing asks for the Meta Pixel too. More code, another deploy, another two weeks.

**With GTM:** Marketing adds the tag, previews it, publishes. Live in minutes, no engineer needed for most changes.

That gap is the entire reason the tool exists.

## The Big 4

**Tags = WHAT fires. Triggers = WHEN it fires. Variables = dynamic VALUES. Data Layer = the BRIDGE between site and GTM.** These four are everything.

### 1. Tags — what to fire

A tag is a snippet of code that runs on your site and sends data to a third-party tool.

- Google Analytics 4 (GA4) event tag
- Google Ads conversion tag
- Meta / Facebook Pixel tag
- Braze Web SDK tag
- Amplitude tracking tag
- Segment `analytics.js` tag
- Custom HTML tag (any custom JavaScript)

### 2. Triggers — when to fire

A trigger tells GTM when to fire a tag. Without a trigger, a tag never runs.

| Trigger | Fires when |
| --- | --- |
| Page View | Every page load |
| Click | User clicks a button |
| Form Submission | User submits a form |
| Scroll Depth | User scrolls 25 / 50 / 75 / 100% |
| Timer | After X seconds on page |
| Custom Event | A specific `dataLayer` event is pushed |
| Element Visibility | A specific element appears on screen |

### 3. Variables — dynamic values

Variables capture dynamic values to pass into tags.

**Built-in:** Page URL, Page Title, Click Text, Click URL, Form ID, Scroll Depth Threshold.

**Custom:**

| Variable type | Reads from |
| --- | --- |
| Data Layer Variable | Values pushed to `dataLayer` |
| JavaScript Variable | JS on the page |
| Cookie | A browser cookie value |
| URL Parameter | The query string, e.g. `?utm_source=email` |

### 4. Data Layer — the bridge

The data layer is a JavaScript object on the page that passes information from the website into GTM.

```js
// Base structure
window.dataLayer = window.dataLayer || [];

// Pushing an event
dataLayer.push({
  event: 'order_placed',
  order_id: 'ORD-456',
  order_value: 2999,
  product_name: 'Running Shoes',
  user_id: 'user_123'
});
```

```
Website action happens
      ↓
dataLayer.push({ event: 'order_placed', value: 2999 })
      ↓
GTM detects the event
      ↓
Trigger fires (Custom Event = 'order_placed')
      ↓
Tags fire (GA4 + Segment + Braze Web SDK)
      ↓
All tools receive the event simultaneously
```

## The container

The container is a small snippet added to every page of the site. It is the foundation — everything runs through it, and it is added **once**, by engineering.

```html
<!-- Added once to the website <head> -->
<script>
(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-XXXXXXX');
</script>
```

`GTM-XXXXXXX` is the unique container ID. One container manages tracking for the entire website.

## How it works, step by step

1. Container code added to the website (once, by engineering)
2. Create **Variables** — what values to capture
3. Create **Triggers** — when to fire
4. Create **Tags** — what to fire
5. Link tag → trigger
6. Test in **Preview Mode**
7. Publish → live immediately

## Setting up a tag — full example

**Goal:** track "Add to Cart" and send it to GA4 + Segment.

**Step 1 — Engineering pushes to the data layer**

```js
dataLayer.push({
  event: 'add_to_cart',
  product_id: 'PROD-789',
  product_name: 'Running Shoes',
  price: 2999,
  category: 'Footwear'
});
```

**Step 2 — Create Data Layer Variables in GTM**

```
DLV - product_name  → dataLayer key: product_name
DLV - price         → dataLayer key: price
DLV - category      → dataLayer key: category
DLV - product_id    → dataLayer key: product_id
```

**Step 3 — Create the trigger**

```
Trigger Type: Custom Event
Event Name:   add_to_cart
Fires on:     All Custom Events matching "add_to_cart"
```

**Step 4 — Create the tags**

Tag 1, GA4 Event:

```
Event Name: add_to_cart
Parameters:
  product_name → {{DLV - product_name}}
  price        → {{DLV - price}}
  category     → {{DLV - category}}
Trigger: add_to_cart
```

Tag 2, Segment Track (Custom HTML):

```html
<script>
  analytics.track('Add to Cart', {
    product_name: '{{DLV - product_name}}',
    price: {{DLV - price}},
    category: '{{DLV - category}}'
  });
</script>
```

**Step 5 — Preview → test → publish.**

## Preview mode and debugging

**Always use Preview Mode before publishing.** A misconfigured tag causes double-tracking or missing data downstream in Braze, Amplitude and Segment. Test first, publish second.

Preview Mode shows you:

- Which tags fired
- Which tags did **not** fire
- What triggered them
- What data layer values were captured
- The order tags fired in

| Issue | Likely cause |
| --- | --- |
| Tag not firing | Trigger condition wrong, or event name mismatch |
| Wrong values | Data layer variable name typo |
| Tag firing twice | Duplicate trigger or duplicate tag |
| Tag firing on the wrong page | Missing trigger filter condition |

## Common tags and triggers

| Tag | Purpose |
| --- | --- |
| GA4 Configuration | Base Google Analytics setup |
| GA4 Event | Track a specific user action |
| Segment | Send events to Segment, which routes to Braze / Amplitude |
| Braze Web SDK | Initialise Braze on web |
| Meta / Facebook Pixel | Track for ad retargeting |
| Google Ads Conversion | Track paid campaign conversions |
| Custom HTML | Any custom JavaScript tracking |

| Trigger | When it fires |
| --- | --- |
| All Pages | Every page load |
| DOM Ready | Page HTML fully loaded |
| Window Loaded | All assets loaded |
| Click - All Elements | Any click on the page |
| Click - Just Links | Only link clicks |
| Form Submission | Any form submitted |
| Custom Event | A specific `dataLayer` event is pushed |
| Scroll Depth | User scrolls 25 / 50 / 75 / 100% |
| Element Visibility | A specific element appears |

## GTM + Segment — the key pattern

This is the pattern worth knowing cold: **GTM collects on web → fires a Segment tag → Segment routes to Braze + Amplitude + Snowflake.** You do not track directly from GTM into Braze.

```
User action on website
      ↓
dataLayer.push({ event: 'checkout_started', value: 4500 })
      ↓
GTM Custom Event trigger fires
      ↓
GTM fires the Segment analytics.track() tag
      ↓
Segment receives the event
      ↓
Routes to Braze + Amplitude + Snowflake simultaneously
```

**Why this pattern:**

- **Single source of truth** — one event tracked, it goes everywhere
- **Easy to add tools** — add a Segment destination, not a new GTM tag
- **Consistent data** — the same event properties across every tool

## Real use cases

### 1. Track the full checkout flow

Data layer pushes, by engineering:

```js
dataLayer.push({ event: 'checkout_started', cart_value: 4500, item_count: 3 });
dataLayer.push({ event: 'payment_info_entered', payment_method: 'credit_card' });
dataLayer.push({ event: 'order_placed', order_id: 'ORD-789', cart_value: 4500, coupon_code: 'SAVE10' });
```

GTM setup: three Custom Event triggers, three Segment Track tags, data layer variables for each property.

Result in Braze: `checkout_started` triggers an abandoned-checkout Canvas after 1 hour; `order_placed` triggers the order confirmation email.

### 2. UTM parameter tracking

Track where users came from using URL parameters.

```
https://app.com?utm_source=email&utm_campaign=cart_abandonment&utm_medium=crm
```

```
UTM Source   → URL Parameter → utm_source
UTM Campaign → URL Parameter → utm_campaign
UTM Medium   → URL Parameter → utm_medium
```

```js
analytics.track('Page Viewed', {
  utm_source:   '{{UTM Source}}',
  utm_campaign: '{{UTM Campaign}}',
  utm_medium:   '{{UTM Medium}}'
});
```

This is how you tie a Braze campaign to a web conversion — CRM activity connected directly to website behaviour.

### 3. Scroll depth for content engagement

```js
// Trigger: Scroll Depth → 75%
analytics.track('Article Engaged', {
  page_title:   '{{Page Title}}',
  page_url:     '{{Page URL}}',
  scroll_depth: '75%'
});
```

Users who read 75%+ of an article are a high-intent audience — target them with an upgrade campaign.

### 4. Form submission tracking

```js
// Trigger: Form Submission, fires on forms matching ID = "signup-form"
analytics.track('Form Submitted', {
  form_id:   '{{Form ID}}',
  form_name: 'signup-form',
  page_url:  '{{Page URL}}'
});
```

## Data governance

| Task | What it means |
| --- | --- |
| Naming conventions | Consistent names, e.g. `TAG - Segment - Order Placed` |
| Version control | GTM versions every publish — roll back if something breaks |
| Trigger conditions | Add page / URL conditions so tags don't fire everywhere |
| Preview and test | Always test in Preview Mode before publishing |
| Tracking documentation | Keep a doc of all events, triggers and their GTM setup |
| Avoid tag bloat | Remove unused tags — they slow down page load |

## Interview points

The thing that separates a good answer from a great one: talk about GTM as a **system**, not a tool. Data quality, testing, and how it connects onward to Segment → Braze.

- "GTM decouples tracking from engineering — marketers manage tags independently."
- Always mention Preview Mode and testing before publishing. It shows a careful mindset.
- Know the data layer cold. It is the heart of GTM.
- The integration line: "GTM fires Segment tags → Segment routes to Braze and Amplitude — one tracking event, everywhere."
- Mention UTM tracking — it connects campaigns to web conversions.
- Mention version control and naming conventions — that is a governance mindset.
- A concrete example beats theory: "I set up GTM custom event triggers for checkout events, fired Segment track tags, which routed to Braze to trigger the abandoned cart Canvas — without a single code deployment."

### Quick revision

| Concept | Key point |
| --- | --- |
| GTM | Tag management — tracking without code changes |
| Tag | What fires — a snippet sent to a tool |
| Trigger | When it fires — page view, click, custom event |
| Variable | Dynamic values — data layer, URL params, cookies |
| Data Layer | The bridge between website and GTM |
| Container | A single snippet, added once, manages all tags |
| Preview Mode | Always test before publishing |
| GTM + Segment | GTM collects → Segment routes → Braze / Amplitude receive |
| UTM tracking | Connects campaigns to web conversions |
| Governance | Naming, testing, versioning, documentation |

### The full loop

```
Braze sends email with UTM links
      ↓
User clicks → lands on website
      ↓
GTM reads UTM parameters
      ↓
User does an action → dataLayer.push(event)
      ↓
GTM trigger fires → Segment tag fires
      ↓
Segment routes to Braze + Amplitude + Snowflake
      ↓
Braze triggers the next campaign step
Amplitude measures funnel conversion
Snowflake stores the raw event
      ↓
Hightouch syncs insights back to Braze
```

---

**Next:** [02 — Segment CDP](./02-segment.md) · [Back to all topics](../README.md)
