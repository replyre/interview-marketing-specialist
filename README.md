# The Modern Martech Stack — Study Notes

Nine topics, one data pipeline: **GTM · Segment · Amplitude · SQL · Snowflake · BigQuery · dbt · Hightouch · Braze · Liquid.**

Most guides explain these tools one at a time. That is not how they're used, and it is not how you get asked about them. They're one pipeline — an event gets collected in one place, unified in another, analysed in a third, stored in a fourth and acted on in a fifth. These notes are written that way: every page says where its tool sits in the chain and what hands off to it.

Written as preparation for a marketing specialist interview. Kept because they turned out to be a better day-to-day reference than anything I could find in one place.

**Who this is for:** marketing ops, CRM, lifecycle and growth people working in a modern data stack — and anyone interviewing for those roles.

---

## The pipeline

```
  COLLECT        UNIFY        UNDERSTAND     STORE & QUERY     ACTIVATE       ENGAGE
  ───────       ───────       ──────────     ─────────────     ────────      ───────
    GTM    →    Segment   →    Amplitude  →    Snowflake   →   Hightouch  →   Braze
                                                BigQuery                      Liquid
                                                SQL · dbt
     ↑                                                                           │
     └────────────────────────  the loop closes  ────────────────────────────────┘
```

Read them in this order the first time. After that, each page stands alone.

## The notes

| # | Topic | Read | Download | Stage |
| --- | --- | --- | --- | --- |
| 01 | **Google Tag Manager** — tags, triggers, variables, the data layer | [md](./docs/01-gtm.md) | [pdf](./pdf/gtm.pdf) | Collect |
| 02 | **Segment CDP** — the 3 core calls, identity resolution, sources & destinations | [md](./docs/02-segment.md) | [pdf](./pdf/segment-cdp.pdf) | Unify |
| 03 | **Amplitude** — events, the 5 core charts, cohorts, retention | [md](./docs/03-amplitude.md) | [pdf](./pdf/amplitude.pdf) | Understand |
| 04 | **SQL** — joins, CTEs, window functions, the segmentation queries that actually come up | [md](./docs/04-sql.md) | [pdf](./pdf/sql.pdf) | Query |
| 05 | **Snowflake & BigQuery** — warehouse fundamentals, and how the two differ | [md](./docs/05-warehouse.md) | [pdf](./pdf/snowflake-bigquery.pdf) | Store |
| 06 | **Hightouch, ETL & dbt** — reverse-ETL, sync modes, warehouse → Braze | [md](./docs/06-hightouch.md) | [pdf](./pdf/hightouch-dbt.pdf) | Activate |
| 07 | **Braze** — Canvases, campaigns, segments, connected content | [md](./docs/07-braze.md) | [docx](./pdf/braze-complete-reference.docx) | Engage |
| 08 | **Liquid** — the personalization syntax inside Braze | [md](./docs/08-liquid.md) | [pdf](./pdf/liquid.pdf) | Engage |
| 09 | **Tool alternatives** — Braze vs MoEngage vs Clevertap vs WebEngage, and the rest | [md](./docs/09-alternatives.md) | [pdf](./pdf/tool-alternatives.pdf) | — |

**[→ The interview question bank](./INTERVIEW-QUESTIONS.md)** — every question from all nine topics in one file, with short answers.

## If you only read three

Short on time? [Segment](./docs/02-segment.md), [Hightouch](./docs/06-hightouch.md), and the [question bank](./INTERVIEW-QUESTIONS.md). Those cover the parts people most often can't explain: how data gets unified, and how it gets back out of the warehouse into the tools that actually message users.

## If the job description lists a different tool

If it says MoEngage, Clevertap or WebEngage instead of Braze, the concepts transfer almost entirely. [09 — Tool alternatives](./docs/09-alternatives.md) maps which tools are close to which, and how to answer "have you used X?" honestly when you haven't.

---

## Found this useful?

⭐ **Star the repo** so you can find it again — that's genuinely the only thing I'd ask.

Corrections and gaps are welcome. If something here is wrong, or there's a question these notes don't answer, [open an issue](https://github.com/replyre/interview-marketing-specialist/issues) and I'll fix it or add it.

## License

[CC BY 4.0](./LICENSE) — use them, adapt them, share them. Attribution appreciated, not enforced.
