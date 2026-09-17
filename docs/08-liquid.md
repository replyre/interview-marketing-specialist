# Liquid Templating

**Stage: Engage.** Braze decides *who* gets a message. Liquid decides what that message actually says for each individual person.

> **The one rule that catches everyone:** always use `| default: "fallback"` on any user attribute. A null value doesn't fail loudly — it renders as nothing, and your email goes out saying "Hi ,".

📄 [Download the PDF](../pdf/liquid.pdf)

---

## Contents

1. [If / Else / Elsif](#if--else--elsif)
2. [Unless](#unless)
3. [Case / When](#case--when)
4. [Filters](#filters)
5. [Assign & Capture](#assign--capture)
6. [For loops](#for-loops)
7. [Arrays & data manipulation](#arrays--data-manipulation)
8. [Connected Content](#connected-content)
9. [Braze-specific variables](#braze-specific-variables)
10. [Abort, Content Blocks & subject lines](#abort-content-blocks--subject-lines)
11. [Full advanced example](#full-advanced-example)

---

## If / Else / Elsif

*Beginner.* The foundation of Liquid logic. `if` checks a condition, `elsif` adds more, `else` is the fallback.

> 📌 Always close with `{% endif %}` — forgetting it is the #1 mistake in Braze.

```liquid
{% if user.plan == "premium" %}
  Welcome, VIP!
{% elsif user.plan == "basic" %}
  Upgrade for more benefits!
{% else %}
  Please sign up.
{% endif %}
```

**Tier-based email:**

```liquid
{% if custom_attribute.${user_tier} == "gold" %}
  Early access sale starts NOW for Gold members!
{% elsif custom_attribute.${user_tier} == "silver" %}
  Sale opens for you in 24 hours!
{% else %}
  Sale starts tomorrow. Don't miss it!
{% endif %}
```

**Interview tips:** always use `| default: "fallback"` on variables to handle nulls, and combine `if` with custom attributes for tier- or plan-based personalization.

## Unless

*Beginner.* `unless` runs when the condition is **false**. It's the cleaner alternative to `if NOT condition`.

```liquid
{% unless condition %}
  ...content shown when condition is FALSE...
{% endunless %}
```

**Hide a promo from premium users:**

```liquid
{% unless user.is_premium %}
  Get 20% off your first order!
{% endunless %}
```
→ *Shows only to non-premium users.*

**Re-engagement:**

```liquid
{% unless user.last_login_days < 7 %}
  We miss you! Come back and explore.
{% endunless %}
```
→ *Shows only if the user hasn't logged in within 7 days.*

Use `unless` when the condition is naturally negative — it reads much cleaner in review.

## Case / When

*Beginner.* Use `case/when` instead of stacked `elsif` blocks when checking **one variable against many values**. Think of it as a switch statement — and always add `{% else %}` as a fallback.

```liquid
{% case variable %}
{% when "value1" %}  ...
{% when "value2" %}  ...
{% else %}           ...
{% endcase %}
```

**Language-based greeting** — very common in Braze:

```liquid
{% case ${language} %}
{% when "hi" %}  नमस्ते, {{ ${first_name} }}!
{% when "es" %}  ¡Hola, {{ ${first_name} }}!
{% when "fr" %}  Bonjour, {{ ${first_name} }}!
{% else %}       Hello, {{ ${first_name} }}!
{% endcase %}
```

## Filters

*Beginner.* Filters transform output values using the `|` pipe operator, and they chain.

> 📌 Always use `| default: "value"` on any user attribute — null values will break your message otherwise.

| Filter | What it does | Example |
| --- | --- | --- |
| `upcase` | ALL CAPS | `{{ name \| upcase }}` |
| `downcase` | all lowercase | `{{ name \| downcase }}` |
| `capitalize` | First letter caps | `{{ name \| capitalize }}` |
| `default` | Fallback if nil | `{{ name \| default: "there" }}` |
| `truncate` | Limit characters | `{{ title \| truncate: 50 }}` |
| `strip` | Remove whitespace | `{{ input \| strip }}` |
| `plus` / `minus` / `times` / `divided_by` | Math | `{{ price \| times: 0.9 }}` |
| `round` / `ceil` / `floor` | Round numbers | `{{ price \| round: 2 }}` |
| `date` | Format dates | `{{ date \| date: "%d %b %Y" }}` |
| `size` | Count items / chars | `{{ array \| size }}` |
| `replace` | Replace substring | `{{ str \| replace: "old","new" }}` |
| `prepend` / `append` | Add text before / after | `{{ price \| prepend: "₹" }}` |

**Chaining:**

```liquid
{{ ${first_name} | default: "there" | capitalize | append: "!" }}
// → "John!" or "There!" if the name is null
```

**Date formatting:**

```liquid
{{ event_properties.${order_date} | date: "%d %B %Y" }}
// → "14 March 2024"
```

## Assign & Capture

*Beginner.* `assign` stores a simple value. `capture` stores a full rendered block of text. Both create reusable variables.

**Assign — dynamic discount:**

```liquid
{% assign discount = 10 %}
{% if custom_attribute.${user_tier} == "gold" %}
  {% assign discount = 30 %}
{% elsif custom_attribute.${user_tier} == "silver" %}
  {% assign discount = 20 %}
{% endif %}
Your discount: {{ discount }}% off!
```

**Capture — reusable message block:**

```liquid
{% capture promo_msg %}
  Hey {{ ${first_name} }}, your cart has
  {{ user.cart_count }} items waiting!
{% endcapture %}

{{ promo_msg }}   // reuse anywhere in the message
```

Use `capture` when you need to build a message once and reuse it.

## For loops

*Intermediate.* Loops iterate over arrays — lists of products, orders, categories. Liquid gives you helper variables inside every loop.

> 📌 Always use `limit:` in loops for emails — you don't want to list 50 cart items. Use `{% else %}` inside `for` to handle empty arrays.

```liquid
{% for item in array limit:3 %}
  {{ forloop.index }}   ← position (1-based)
  {{ forloop.first }}   ← true on first item
  {{ forloop.last }}    ← true on last item
  {{ item.name }}
{% else %}
  No items found.
{% endfor %}
```

**Abandoned cart email:**

```liquid
Hi {{ ${first_name} }}, you left these behind:

{% for item in user.cart_items limit:3 %}
  {% if forloop.first %}⭐ Top Pick: {% endif %}
  {{ forloop.index }}. {{ item.name }} — ₹{{ item.price }}
{% endfor %}

{% if user.cart_items.size > 3 %}
  ...and {{ user.cart_items.size | minus: 3 }} more items!
{% endif %}
```

| Feature | Syntax | Use when |
| --- | --- | --- |
| Limit | `limit:3` | Show only the first N items |
| Offset | `offset:2` | Skip the first N items |
| Break | `{% break %}` | Exit the loop early |
| Continue | `{% continue %}` | Skip the current iteration |
| Else | `{% else %}` | Handle empty arrays |

## Arrays & data manipulation

*Intermediate.* Liquid's array methods filter, transform and extract data from lists without writing complex loops.

> 📌 `where` + `map` are the power combo — filter items, then extract just the field you need.

| Method | What it does | Example |
| --- | --- | --- |
| `split` | String → Array | `"a,b,c" \| split: ","` |
| `join` | Array → String | `arr \| join: ", "` |
| `first` / `last` | Get first or last item | `arr \| first` |
| `size` | Count items | `arr \| size` |
| `where` | Filter by property | `arr \| where: "on_sale", true` |
| `map` | Extract one field from all | `arr \| map: "name"` |
| `uniq` | Remove duplicates | `arr \| uniq` |
| `sort` | Sort by property | `arr \| sort: "price"` |

**Wishlist back-in-stock email:**

```liquid
{% assign wishlist = user.wishlist_items | where: "in_stock", true %}

{% if wishlist.size > 0 %}
  {{ wishlist.size }} item(s) from your wishlist are back!
  {% for item in wishlist limit:3 %}
    {{ forloop.index }}. {{ item.name }} — ₹{{ item.price }}
  {% endfor %}
{% else %}
  Here are some similar picks you might love
{% endif %}
```

## Connected Content

*Advanced.* Connected Content makes a **live API call at send time** and injects real-time data into the message. The most powerful Braze + Liquid feature.

> 📌 It runs at send time — always live data. Always null-check the response or use `abort_message`. Use `:cache` for data that doesn't change often.

```liquid
{% connected_content https://api.example.com/data
  :headers {"Authorization": "Bearer TOKEN"}
  :method post
  :body {"user_id": "{{${user_id}}}"}
  :save result
  :cache 3600
%}

{% if result == blank %}
  {% abort_message("API returned empty") %}
{% endif %}

{{ result.field }}
```

| Parameter | Purpose |
| --- | --- |
| `:save name` | Store the response in a variable |
| `:headers {}` | Pass auth tokens and headers |
| `:method post` | Use POST instead of GET |
| `:cache 3600` | Cache for N seconds |
| `:content_type` | Specify the response format |

**Live loyalty points:**

```liquid
{% connected_content https://api.app.com/loyalty/{{${user_id}}}
  :headers {"Authorization": "Bearer TOKEN"}
  :save loyalty :cache 1800
%}

You have {{ loyalty.points }} reward points!

{% if loyalty.points >= 500 %}
  Redeem a FREE reward now!
{% else %}
  {{ 500 | minus: loyalty.points }} more points to unlock a reward!
{% endif %}
```

**Interview points:** always mention null checks (a data quality signal), `abort_message` to cancel a send when data is missing, `:cache` for performance, and that Connected Content runs at send time so it's always real-time.

## Braze-specific variables

Braze exposes different variable types depending on how a campaign is triggered. Knowing **which to use when** is the thing that gets tested.

> 📌 **The most-asked Braze-Liquid question: `event_properties` vs `canvas_entry_properties`.** `event_properties` works only in step 1. `canvas_entry_properties` works across **all** Canvas steps.

| Variable type | Syntax | Use when |
| --- | --- | --- |
| Standard attributes | `{{ ${first_name} }}` | Built-in Braze profile fields |
| Custom attributes | `{{ custom_attribute.${tier} }}` | Your own custom user data |
| Event properties | `{{ event_properties.${order_id} }}` | Action-triggered campaigns, **step 1 only** |
| Canvas entry properties | `{{ canvas_entry_properties.${plan} }}` | Across **all** Canvas steps |
| API trigger properties | `{{ api_trigger_properties.${value} }}` | API-triggered sends with dynamic data |

**Standard attributes:**

```liquid
{{ ${first_name} | default: "there" }}
{{ ${email} }}
{{ ${city} }}
{{ ${language} }}
{{ ${device_os} }}
{{ ${most_recent_app_version} }}
```

**Event properties — order confirmation:**

```liquid
Hi {{ ${first_name} }}, your order is confirmed!

Order ID: {{ event_properties.${order_id} }}
Items: {{ event_properties.${item_count} }}
Total: ₹{{ event_properties.${order_total} }}
Delivery by: {{ event_properties.${estimated_delivery} }}
```

**Canvas entry properties — a trial flow across all steps:**

```liquid
// Step 1 — Day 0 Welcome
Welcome to your {{ canvas_entry_properties.${plan_name} }} trial!
You have {{ canvas_entry_properties.${trial_days} }} days to explore.

// Step 4 — Day 5 Reminder (the same entry props still work)
Your {{ canvas_entry_properties.${plan_name} }} trial ends in
{{ canvas_entry_properties.${trial_days} | minus: 5 }} days! Upgrade now.
```

That second block is exactly why the distinction matters — `event_properties` would be empty by step 4.

**Full campaign — abandoned cart, combining everything:**

```liquid
Hey {{ ${first_name} }}, you left something behind!

{{ event_properties.${product_name} }} — ₹{{ event_properties.${product_price} }}

{% if event_properties.${discount_available} == true %}
  We're holding {{ event_properties.${discount_percent} }}% off for 2hrs!
{% else %}
  Selling fast — grab it before it's gone!
{% endif %}

{% if custom_attribute.${user_tier} == "gold" %}
  As a Gold member, you also get FREE delivery!
{% endif %}
```

## Abort, Content Blocks & subject lines

*Advanced.* `abort_message` ensures data quality, Content Blocks enable reusability, and Liquid in subject lines drives open rates.

> 📌 `abort_message` says you care about data quality. Content Blocks say you think about scale. Together, they read as senior-level thinking.

### abort_message

Silently cancels the send when data is missing or a user doesn't qualify. The reason string appears only in your Braze logs — users never see it.

**Abort if the cart is empty:**

```liquid
{% if user.cart_items.size == 0 %}
  {% abort_message("User has empty cart") %}
{% endif %}

Hi {{ ${first_name} }}, you left {{ user.cart_items.size }} items behind!
```

**Abort if already purchased:**

```liquid
{% if custom_attribute.${has_purchased} == true %}
  {% abort_message("User already converted") %}
{% endif %}

Complete your first purchase and get 10% off!
```

**Abort if Connected Content fails:**

```liquid
{% connected_content https://api.app.com/offers/{{${user_id}}}
  :save offer
%}
{% if offer == blank %}
  {% abort_message("No offer data returned") %}
{% endif %}

{{ offer.title }} — {{ offer.discount }}% off!
```

### Content Blocks

Reusable Liquid snippets saved in Braze. Update once → updates everywhere they're used.

```liquid
{{content_blocks.${block_name}}}
```

**Reusable email footer:**

```liquid
// Content Block: email_footer
Questions? Contact support@yourapp.com
Unsubscribe | Privacy Policy
© 2024 YourApp. All rights reserved.

// Used in any campaign:
Hi {{ ${first_name} }}, your order has shipped!
{{content_blocks.${email_footer}}}
```

**Reusable loyalty status block:**

```liquid
// Content Block: loyalty_status
{% connected_content https://api.app.com/loyalty/{{${user_id}}}
  :save loyalty :cache 1800 %}
Points: {{ loyalty.points }} | Tier: {{ custom_attribute.${user_tier} | capitalize }}

// Drop into any email:
{{content_blocks.${loyalty_status}}}
```

### Liquid in subject lines & push

```liquid
// First name
{{ ${first_name} }}, your cart is waiting!

// Tier-based subject
{% if custom_attribute.${user_tier} == "gold" %}
  Gold Members: Exclusive 30% off starts NOW
{% else %}
  Your special offer is here — open to reveal!
{% endif %}

// Urgency subject
{% assign hrs = event_properties.${offer_expiry_hours} %}
{% if hrs <= 2 %}
  Only {{ hrs }}hrs left — don't miss out!
{% else %}
  {{ ${first_name} }}, your offer expires in {{ hrs }} hours
{% endif %}
```

Liquid works in subject lines, push, in-app **and** email body. Mention all the channels — most people only think of the body.

## Full advanced example

Connected Content + abort + Content Blocks + every variable type + case/when, in one template. Subscription expiry, 3 days before:

```liquid
// SUBJECT LINE:
{{ ${first_name} }}, your {{ event_properties.${plan_name} }} expires in 3 days

// EMAIL BODY:
{% if event_properties.${plan_name} == blank %}
  {% abort_message("Missing plan name") %}
{% endif %}

Hi {{ ${first_name} }},

Your {{ event_properties.${plan_name} }} plan expires on
{{ event_properties.${expiry_date} | date: "%d %B %Y" }}.

{{content_blocks.${loyalty_status}}}

{% connected_content https://api.app.com/renewal/{{${user_id}}}
  :headers {"Authorization": "Bearer TOKEN"}
  :save renewal :cache 3600
%}

{% if renewal.discount > 0 %}
  Renew today — get {{ renewal.discount }}% off!
  Code: {{ renewal.coupon_code }}
{% else %}
  Renew now to keep uninterrupted access.
{% endif %}

{% case custom_attribute.${user_tier} %}
{% when "gold" %}
  500 bonus points added to your account!
{% when "silver" %}
  Renew to unlock free shipping!
{% else %}
  Join the loyalty program when you renew!
{% endcase %}

{{content_blocks.${email_footer}}}
```

### Final interview points

- **`abort_message`** = a data quality mindset. Always mention it.
- **Content Blocks** = scalability thinking — reusable across campaigns.
- **`event_properties` vs `canvas_entry_properties`** = the most-asked Braze-Liquid question.
- **Connected Content + abort + null checks** together = the senior-level approach.
- Liquid works in **subject lines, push, in-app and email body** — mention all channels.

---

**Previous:** [07 — Braze](./07-braze.md) · **Next:** [09 — Tool alternatives](./09-alternatives.md) · [Back to all topics](../README.md)
