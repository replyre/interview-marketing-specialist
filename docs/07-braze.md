# Braze

**Stage: Engage.** Everything upstream exists so this step can send the right message to the right person at the right moment.

> **The mental model:** **USERS → DATA → MESSAGES.** Every person has a User Profile. That profile stores data (attributes + events). Braze uses that data to send the right message on the right channel at the right time.

📄 [Download the reference](../pdf/braze-complete-reference.docx)

**Braze is event-driven and profile-based.** Every campaign, segment and personalization reads from the User Profile. *If data isn't in the profile, you can't use it.* That single sentence explains most of what follows.

---

## Contents

1. [User profiles](#user-profiles)
2. [Identity — anonymous vs identified](#identity--anonymous-vs-identified)
3. [Campaigns](#campaigns)
4. [Canvas — multi-step journeys](#canvas--multi-step-journeys)
5. [Segmentation](#segmentation)
6. [Events & tracking](#events--tracking)
7. [Deliverability & send controls](#deliverability--send-controls)
8. [Advanced features](#advanced-features)
9. [The QA process](#the-qa-process)
10. [Scenario answers](#scenario-answers)
11. [Cheat sheet](#cheat-sheet)

---

## User profiles

Every user profile contains four data types.

| Data type | What it is | Example |
| --- | --- | --- |
| **Standard attributes** | Built-in fields, no setup needed | `first_name`, `email`, `country`, `language`, `signup_date` |
| **Custom attributes** | You define them — *who they are* | `subscription_tier: premium`, `total_orders: 12` |
| **Custom events** | Timestamped actions — *what they did* | `order_placed` (12x), `promo_used` (2x) |
| **Subscription states** | What channels they're opted into | `email: opted_in`, `push: enabled`, `sms: opted_in` |

## Identity — anonymous vs identified

| Type | ID used | When |
| --- | --- | --- |
| **Anonymous** | `device_id` (auto-generated) | Before login — browsing, pre-signup |
| **Identified** | `external_id` (your system's user ID) | After login or signup |

The merge happens when you call:

```js
braze.changeUser('your_internal_user_id_123');
```

This merges the anonymous profile into the identified one. All pre-login events carry over.

### ⚠️ The most common identity mistake

```js
braze.changeUser('sarah@gmail.com');   // ❌ WRONG — never use email as the ID
braze.changeUser('usr_a7f3k92');       // ✅ CORRECT — always your internal stable ID
```

**Why:** if Sarah changes her email, you create a duplicate profile. Thousands of ghost users accumulate.

**Tricky edge case:** two users sharing one device — each `changeUser()` switches the active profile, and anonymous events before the first login go to whoever logs in first.

## Campaigns

A Campaign = one message (or A/B test) sent to a defined audience.

**Build steps:** Channel → Compose → Delivery → Target Audience → Conversion Events → Launch.

### The 4 delivery types — memorise these

| Type | How it triggers | Best for |
| --- | --- | --- |
| **Scheduled** | Fixed date/time you set | Newsletters, weekly digests, promotions |
| **Action-Based** | Braze detects a user event, then sends | Behavioural triggers — first purchase, cart abandon |
| **API-Triggered** | Your backend calls the Braze API | Transactional — order confirm, shipping update |
| **Recurring Scheduled** | Same as scheduled, repeats on a cadence | Monthly billing reminders, weekly reports |

### ⚠️ Action-Based vs API-Triggered — the difference interviewers test

- **Action-Based:** Braze watches for the event internally. Near real-time, slight delay.
- **API-Triggered:** *your* server fires the send. Instant. Used when the data lives server-side (order ID, tracking number). It also lets you pass `trigger_properties` — data available only for that specific send.

**Rule of thumb: transactional messages (receipts, shipping) = API-Triggered, always.**

## Canvas — multi-step journeys

Canvas = an automated journey with multiple messages, delays, branches and logic.

```
User signs up → [Delay: 0min] → [Welcome Email]
→ [Delay: 1 day] → [Action Path: completed profile?]
    YES → [Push: next steps]
    NO  → [Email: complete your profile nudge]
→ [Delay: 2 days] → [Action Path: placed first order?]
    YES → EXIT (converted)
    NO  → [SMS: 20% off first order]
```

### Every Canvas step type

| Step | What it does | Key detail |
| --- | --- | --- |
| **Message Step** | Sends a message (email/push/SMS/in-app/webhook/content card) | Like a campaign, but inside a journey |
| **Delay Step** | Waits before the next step | Fixed time, until a day of week, or until a time in the user's timezone |
| **Action Path** | Branches based on what the user **does** | Users **wait** here for the full window. Splits into YES / Everyone Else |
| **Audience Path** | Branches based on who the user **is** | Evaluated **instantly** — no waiting. Attribute-based splits |
| **Experiment Step** | A/B splits traffic between paths | Can auto-send the winning variant. Users are locked to their variant |
| **User Update Step** | Updates an attribute silently | No message sent. Sets `completed_onboarding=true` etc. |
| **Exception Event** | Exits the user from the Canvas if an event occurs | Prevents a discount send *after* the user already purchased |

### ⚠️ Canvas tricky parts

- **Action Path vs Audience Path:** Action Path **waits** (a time window). Audience Path is **instant**. Mixing these up breaks journeys — and it's a favourite interview question.
- A Delay of "until next Monday" can mean a wait of up to 6 days 23 hours. Warn stakeholders.
- **Exception Events are critical** — without them, users in a win-back Canvas still get a discount after buying at full price.
- **Experiment Step:** users don't switch variants mid-test. They stay in their assigned path.

### Canvas entry settings

| Setting | What it controls | Gotcha |
| --- | --- | --- |
| **Who enters** | Entry segment + trigger event or schedule | Segment is evaluated at entry time |
| **Entry Controls** | Max users/day, date window for the Canvas | Throttles how fast users enter |
| **Re-entry** | Can a user enter again? After how long? | **The #1 source of bugs** |

### ⚠️ Re-entry — the #1 Canvas bug in production

Re-entry set to "allow any time" = the user triggers the entry event twice = enters the Canvas twice = **double messages**.

**Fix:** set a re-entry window, e.g. "not within 30 days." Always ask: *should this user be able to go through this flow more than once?* If yes, set a cooldown.

## Segmentation

A Segment = a saved filter defining a group of users. **Evaluated live at send time**, not frozen at creation.

| Category | Examples |
| --- | --- |
| Custom attributes | `plan_type = premium`, `total_orders > 5`, `country = US` |
| Custom events | has done `purchase` at least 3× in last 30 days |
| Purchase activity | has purchased in last 14 days, total spend > $100 |
| Session activity | last used app more than 30 days ago |
| Subscription state | push enabled = true, email opted_in |
| Device / app | device type = iOS, app version > 3.0 |
| Location | country = UK, city = London, timezone = EST |

### AND / OR logic — where beginners always get burned

**Filters *within* the same group = AND. Filters in *different* groups = OR.**

```
GROUP 1: [country = US]  AND  [plan = premium]
   OR
GROUP 2: [country = UK]  AND  [plan = premium]

= Premium users in the US or UK
```

> ⚠️ Getting this backwards can send to the wrong 500,000 people. **Always check segment size after building.** If it's wildly off from what you expected, your logic is wrong. Sanity-check it against your known DAU/MAU numbers.

### Segment Extensions — SQL-based audiences

When standard filters aren't enough, write SQL against your warehouse:

```sql
-- Users who bought shoes but never bought accessories
SELECT DISTINCT user_id FROM purchases
WHERE category = 'shoes'
AND user_id NOT IN (
  SELECT user_id FROM purchases WHERE category = 'accessories'
)
AND purchase_date >= DATEADD(day, -60, CURRENT_DATE)
```

> ⚠️ **Extensions refresh on a schedule, not in real time.** A user who qualifies today may not appear until the next refresh cycle, possibly hours later. Don't use extensions for instant behavioural triggers — use standard event filters for those.

## Events & tracking

Events power every trigger, segment and personalization. Without clean event data, everything downstream breaks.

### The 3 types of tracking data

```js
// Custom Event — something the user DID
braze.logCustomEvent('order_placed', {
  order_id: 'ORD-789',
  total_value: 49.99,
  category: 'electronics'
});

// Custom Attribute — something that describes the user
braze.getUser().setCustomAttribute('subscription_tier', 'premium');
braze.getUser().setCustomAttribute('total_orders', 12);

// Purchase Event — built-in revenue event
braze.logPurchase('product_123', 29.99, 'USD', 1, {
  product_name: 'Running Shoes'
});
```

### ⚠️ Attribute vs event property — the critical difference

| | Custom Attribute | Event Property |
| --- | --- | --- |
| Lives on | The user profile (persists forever) | The event itself (a one-time snapshot) |
| Example | `total_orders: 12` | `order_id: 'ORD-789'` |
| Use in a segment? | ✅ Yes | ⚠️ Limited — via extensions only |
| Liquid usage | `${total_orders}` | `event_properties.${order_id}` |
| Updates over time? | ✅ Yes | ❌ No — frozen at event time |

Attributes are *"this user has a premium plan."* Properties are *"this specific order was $49.99 in electronics."*

### The 3 ways data enters Braze

| Method | How it works | Best for |
| --- | --- | --- |
| **Braze SDK (direct)** | JS/iOS/Android SDK logs events directly | Real-time in-product behaviour |
| **Segment CDP** | App → Segment → Braze | Centralised multi-destination routing |
| **Hightouch (warehouse)** | SQL model in Snowflake → Hightouch syncs attributes | Computed scores, RFM, batch attribute updates |

> 💡 **The interview answer:** "We use a layered approach — Segment for real-time event streaming into Braze, and Hightouch for syncing computed attributes from Snowflake daily. That keeps profiles enriched with both live behavioural data and warehouse-calculated metrics like LTV and RFM scores."

## Deliverability & send controls

### Rate limiting

Caps how many messages Braze sends per **minute**. Protects sender reputation with ESPs.

| Setting | What it does | Gotcha |
| --- | --- | --- |
| Rate limit: 50k/min | A 1M email send takes ~20 mins | Your 9am campaign may not finish until 9:20am |
| No rate limit | Everything sends at full speed | The spike can trigger spam filters on large lists |

### Frequency capping

Limits how many messages a single user receives per day/week/month, **across all campaigns**.

| Scenario | Result |
| --- | --- |
| User hits their cap mid-campaign | Braze **silently skips** them — no error, just lower send numbers |
| Transactional receipt must always send | Exempt that campaign from frequency capping (a checkbox in settings) |
| Checking whether it applied | Look for "skipped due to frequency cap" in campaign analytics |

### Quiet hours

Blocks sends between certain hours in the user's **local** timezone.

| Option | Behaviour | Gotcha |
| --- | --- | --- |
| **Abort** | Message is discarded, never sends | Safest, but you lose the send entirely |
| **Queue to next allowed time** | Sends at 8am next morning | Causes a **spike at 8am** — everyone's queued message fires at once |

### Subscription states

| State | Meaning | When to send |
| --- | --- | --- |
| `opted_in` | User explicitly said yes to marketing | Always safe |
| `subscribed` | Default — not explicitly yes or no | Safe in the US, risky in the EU (GDPR) |
| `unsubscribed` | User said no | **Never** send marketing — legal risk |
| `push enabled` | OS permission granted | Can send push |
| `push disabled` | User denied OS permission | Cannot send push — do not target |

> ⚠️ **"Subscribed" vs "opted-in" is a standard interview question.** `subscribed` is the default state — the user hasn't said yes *or* no. `opted_in` means they actively confirmed consent. In GDPR-heavy markets (EU, UK), only send to `opted_in`. In the US, `subscribed` is generally acceptable, but `opted_in` is best practice.

### Intelligent Timing

ML predicts the best send time per user from historical open/click patterns.

| Scenario | Use it? |
| --- | --- |
| Newsletter, weekly digest | ✅ Yes — non-urgent, per-user timing helps |
| Flash sale ending tonight | ❌ No — time-sensitive, you need a fixed send time |
| New user with no history | Gets a fallback time (usually 3pm local) — set a sensible default |

## Advanced features

### Connected Content — live data at send time

Braze calls an external API when the message sends and injects the response.

```liquid
{% connected_content https://api.yourapp.com/recs?uid={{${user_id}}}
   :save recs
   :cache 3600 %}

{% if recs.__http_status_code__ != 200 %}
  {% abort_message('API failed') %}
{% endif %}

Your top pick: {{ recs.products[0].name }} — ${{ recs.products[0].price }}
```

| Option | Meaning |
| --- | --- |
| `:cache 3600` | Reuse the API response for 1 hour — reduces load |
| `:cache 0` | Fresh call per send — real-time, but high API load |
| `abort_message()` | Cancel the send entirely if the API fails |

> ⚠️ **Without `abort_message`, a failed API call sends the message anyway** — with blank or broken content where the dynamic data should be. Users see a malformed message. Always guard it.

### Webhook campaigns

Send an HTTP request to any external system as if it were a message channel.

- Alert the sales team in Slack when an enterprise user goes inactive
- Create a Zendesk ticket when a VIP user churns
- Update a Salesforce record based on a lifecycle event
- Trigger internal microservices from a Canvas step

### Content Blocks — reusable snippets

Store reusable HTML/Liquid once, reference it everywhere. Change it once → it updates everywhere.

```liquid
{{content_blocks.${standard_email_footer}}}
```

Good for email headers and footers, promotional banners used across campaigns, and standard unsubscribe blocks for compliance.

> 💡 *"How do you maintain consistency across 50 email campaigns?"* → Content Blocks. Change the footer in one place, all 50 update.

### Global Control Group

Reserve X% of **all** users (e.g. 5%) who receive **zero** Braze messages platform-wide. After 30–90 days, compare their behaviour to the messaged population.

It answers: *does our entire messaging program actually drive incremental value?* This is different from campaign-level control groups — it's the whole program. Most companies set it once at launch and leave it running.

> ⚠️ **Senior signal.** Most candidates have never heard of this. Mentioning it says you think at program level, not campaign level.

### Braze Currents — stream engagement data out

Real-time export of all Braze engagement events into your warehouse or analytics tool.

| What it streams | Destinations |
| --- | --- |
| Email: sent, delivered, opened, clicked, bounced, unsubscribed | Snowflake, AWS S3 |
| Push: sent, delivered, opened, bounced | Segment, Amplitude |
| Canvas: entry, exit, step progression | Mixpanel, Google Cloud |
| In-app: impressions, clicks, dismissals | Any supported connector |

> 💡 "We used Braze Currents to stream all engagement events into Snowflake. That let us JOIN campaign data with purchase behaviour in dbt models to calculate true revenue attribution per campaign — not just open rates."

Without Currents you simply cannot join Braze engagement data to product and purchase data in the warehouse.

### In-app messages + permission priming

In-app messages display while the user is active in the app. No opt-in required. Types: Slideup, Modal, Fullscreen, Custom HTML.

**Permission priming** is the senior tactic:

```
Problem: the iOS push permission prompt gives you ONE chance.
         If the user says no, you can NEVER ask again on that device.

Solution: show an in-app message BEFORE triggering the OS dialog:
          "Enable notifications to get order updates?"  [Yes] [Not now]

  If YES → trigger the OS prompt (higher acceptance — they're primed)
  If NO  → wait, try again later with a different value prop
```

Reported to lift push opt-in rates roughly 2–3× versus showing the OS dialog directly.

### SDK vs REST API

| | Braze SDK (client-side) | REST API (server-side) |
| --- | --- | --- |
| Runs in | The user's app or browser | Your backend server |
| Tracks | Sessions, in-app events, push tokens | Bulk events, attribute updates |
| Displays | In-app messages | N/A |
| Used by | Mobile and front-end engineers | Backend engineers, Hightouch, pipelines |
| Key endpoints | N/A | `/users/track`, `/users/identify`, `/campaigns/trigger` |

> **"How do you update 500,000 user attributes at once?"** → the `/users/track` endpoint with batching (max 75 users per call), or Hightouch, which handles batching automatically from the warehouse. Never manually.

### Data Points — how Braze bills

Braze charges by **Data Points**. Every time you *update* a custom attribute = 1 data point.

| Action | Costs a data point? |
| --- | --- |
| Set `custom_attribute.subscription_tier = premium` | ✅ Yes — 1 data point |
| Read an attribute in Liquid | ❌ No |
| Log a session | ❌ No |
| Send a message | ❌ No |
| Update a standard attribute (`first_name`, `email`) | ❌ No |

> ⚠️ **Cost optimisation — another senior signal.** A Hightouch sync updating 20 attributes on 1M users daily = 20M data points/day, which is a real bill. The fix: only sync attributes that actually **changed**, using an `updated_at` filter in the model.

## The QA process

When asked *"walk me through your process before launching a campaign"* — this is the framework. Interviewers ask it to test operational maturity, and a structured answer beats "I checked it looked fine."

```
1. PREVIEW with edge-case users
   → new user (missing attributes), power user, user with null first_name
   → check Liquid renders correctly and defaults fire for missing values

2. CHECK SEGMENT SIZE — does it match the expected audience?
   → too big or too small = AND/OR logic error. Fix before sending.

3. SEND TEST to the internal Content Test Group
   → at least 3-5 testers across different devices and email clients

4. VERIFY DELIVERY SETTINGS
   → rate limit set? frequency cap exemption if needed? quiet hours configured?

5. CONFIRM THE CONVERSION EVENT is defined
   → what counts as success? what's the conversion window?

6. FINAL REVIEW — entry segment, re-entry settings (Canvas), launch
```

## Scenario answers

### "The wrong audience received a campaign. What do you do?"

1. Immediately pause the campaign
2. Audit the segment filters — check AND/OR logic and filter values
3. Check whether frequency capping was bypassed
4. Pull send logs to understand the exact reach
5. If it's sensitive (wrong pricing), send a correction
6. Post-mortem: update the QA checklist so it can't recur

### "A Canvas isn't sending. How do you debug it?"

1. **Entry segment** — is anyone actually qualifying?
2. **Entry controls** — is the daily entry cap hit?
3. **Step-level filters** — are users being filtered out mid-journey?
4. **Subscription state** — are users opted in for that channel?
5. **Frequency capping / quiet hours** — silently aborting?
6. **Canvas analytics** — check the "not sent" reasons per step

### "A user in a win-back Canvas already purchased. How do you prevent the discount message?"

Add an **Exception Event** to the Canvas: "user made a purchase" → immediately exit. They never receive a discount they don't need, which saves revenue and looks professional.

### "Email open rates dropped 40% in two weeks. Investigate."

1. Deliverability — spam score, IP reputation, bounce rate spike?
2. Did subject lines change recently?
3. Did the target segment change — new filter, different audience?
4. Send time changes — different timezone or quiet hours config?
5. Is it iOS-specific? Apple MPP inflates open rates, so a change there can look like a drop
6. Compare by segment — is it global or isolated to one audience?
7. Check for an unsubscribe spike — signals message fatigue or the wrong audience

Point 5 is the one that separates a good answer from a generic one.

## Cheat sheet

### Canvas steps at a glance

| Step | Waits? | Based on |
| --- | --- | --- |
| Message Step | No | Sends immediately |
| Delay Step | Yes — time-based | Fixed time or calendar |
| Action Path | Yes — event window | What the user **does** |
| Audience Path | No — instant | Who the user **is** |
| Experiment Step | No — instant split | Random % split |
| User Update Step | No | Updates an attribute silently |
| Exception Event | N/A | Exits the user if the event fires |

### Delivery controls

| Control | Protects | Key gotcha |
| --- | --- | --- |
| Rate limiting | Sender / ESP reputation | A 9am campaign may finish at 9:20am |
| Frequency capping | Users from fatigue | Skips silently — check analytics |
| Quiet hours (abort) | User experience | Message lost entirely |
| Quiet hours (queue) | User experience | Spike at 8am next day |
| Intelligent Timing | Engagement rate | Useless for time-sensitive sends |

### Power phrases

- "I always include a holdout control group to measure true campaign lift, not just raw conversion rate."
- "For transactional messages I use API-Triggered delivery, so the backend controls timing and passes order data as `trigger_properties`."
- "I use Hightouch for incremental syncs only — filtering on `updated_at` — to minimise Braze data point consumption."
- "Before any launch I preview the message against edge-case user profiles, including users with null attribute values."
- "Exception Events are critical in win-back Canvases — without them you send discount codes to users who just paid full price."
- "We use Braze Currents to stream engagement data into Snowflake so we can calculate true revenue attribution per campaign."
- "I think about the Global Control Group at program level, not just campaign-level holdouts."

---

**Previous:** [06 — Hightouch, ETL & dbt](./06-hightouch.md) · **Next:** [08 — Liquid](./08-liquid.md) · [Back to all topics](../README.md)
