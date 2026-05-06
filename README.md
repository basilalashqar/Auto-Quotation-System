# Auto Quotation System

A pipeline that turns inbound RFQ emails into priced, ready-to-send quotations. The operator's job goes from "type everything from scratch" to "review and send."

This document is sanitized — no source code, no credentials, no client identities. Numbers in the screenshots come from a live deployment running 107 days at the time of writing.

---

## 1. What this system does

It watches a shared sales inbox. When email arrives, the system:

- Decides if the email is actually a request for quotation.
- Parses the customer, the line items (description, qty, specs), the project name, the due date.
- Matches each line item to a product variant in the local catalog.
- Looks up any prior quotation in the company's ERP for the same customer and surfaces it.
- Prepares a draft quotation.
- Hands the operator a dashboard showing scored matches, easy wins, and gaps.

The operator reviews the matches, fixes any that look wrong, and sends. They go from typing every quotation to reviewing one.

---

## 2. The problem it solves

Before this system:

- Sales reps copy-pasted item descriptions from emails into spreadsheets.
- Looking up the right product SKU took minutes per line. Some RFQs had 80 line items.
- Customers waited 2–7 days for a quote. Many bought elsewhere.
- Nobody had visibility into the backlog. Stuck RFQs were forgotten until the customer chased them.
- The AI gate was so silent that 1,300+ emails were dropped in three months without anyone noticing.

After: when the system handles a request cleanly, time-to-quote drops to under 30 minutes per RFQ.

---

## 3. How it works (step by step)

```
Inbound email
   │
   ├─→ Classify: is this an RFQ?     (LLM, gpt-4o-mini, structured output)
   │      │
   │      ├─→ no  → mark skipped, stop
   │      └─→ yes → continue
   │
   ├─→ Extract: customer, lines, project, due date    (LLM, JSON schema)
   │      │
   │      └─→ store as RFQ + RFQVersion + line items
   │
   ├─→ For each line item:
   │      ├─→ Heuristic: exact SKU match in catalog
   │      ├─→ Vector search: top-K candidates by embedding similarity
   │      ├─→ LLM rerank: score 20 candidates with structured rubric
   │      └─→ Pick best, record score 0–100, lock if score ≥ 85
   │
   ├─→ Link to ERP: search recent quotations for same customer
   │      │
   │      └─→ heuristic match (name, ref, products) + LLM confirmation
   │
   └─→ Operator dashboard: review matches, override if needed, send
```

Every override an operator makes is recorded and reused the next time a similar description arrives.

---

## 4. System design

**Ingestion.** The shared inbox is polled by a worker every 30 seconds. Each new message becomes an `InboundEmail` row. A job is enqueued for classification.

**Job runner.** Postgres-backed job table with leases, heartbeats, and max-attempts. Workers claim jobs via `SELECT ... FOR UPDATE SKIP LOCKED`. No Redis, no Kafka. The job table is the queue.

**Storage.** PostgreSQL for everything operational — RFQs, line items, embeddings, caches, audit log. JSONB columns for line-item constraints (matched variant, score, locked flag, AI rationale). Separate cache tables for embeddings, ERP linkage results, and match results, all with TTLs.

**Matching pipeline.** Catalog has ~3,500 product variants. Each gets a 1,536-dim embedding generated from name, description, and tags. For each RFQ line: tag-based filter → embedding top-K → LLM rerank against a structured rubric.

**ERP integration.** Read-only XML-RPC into the ERP. Pulls quotations and customers every 6 hours. Never writes. The cost of a wrong write would be far higher than any benefit.

**Output.** A Next.js dashboard for operators. Quotations rendered as PDFs from a templated component. Email-send is a separate background job with idempotency.

---

## 5. Key decisions

**One Postgres for everything.** Job queue, app state, embeddings, caches, audit log — all in one database. One backup, one connection pool, one set of metrics. Scales fine to the load this system actually has.

**LLM as ranker, not retriever.** Embeddings are fast and cheap, and find the right neighborhood. LLMs are slow and expensive but good at picking the right answer from 20 candidates. Putting them in series gives both.

**Score everything, gate on score.** Every match has a 0–100 score. Auto-select fires only above 85. Below 30 the line is flagged "no match." Operators sort by score and triage from the bottom up.

**Cache LLM output aggressively.** A 30-minute cache on classification, 24 hours on ERP linkage, 7 days on embeddings. Cuts about 70% of tokens that would otherwise be spent. Total AI cost is $5.01 across 107 days of production use.

**READ-ONLY against the ERP.** Never write. Sync runs every 6 hours; staleness is acceptable. The cost of a wrong write into a production ERP would not be acceptable.

**Idempotency keys on every job.** Re-running a classification, a match, or a send must not duplicate work. The job table enforces this with a unique index.

---

## 6. What went wrong (real bugs, real days)

**Daily budget caps silently dropped 1,339 emails.** The AI feature had a daily call cap set when daily volume was 5 calls. Volume grew to 250+. Emails started getting marked SKIPPED with reason "AI usage limit exceeded: RFQ_EMAIL daily." Nobody noticed for weeks because the dashboard counted them as "processed."

**OpenAI quota exhausted mid-day.** 14 RFQs sat unprocessed for 8 hours one day. The lock-after-call mechanism worked correctly (no retry storm), but no alert fired.

**Two false-positive linker matches.** "Jabal United" matched "United Materials" because both contained the token "united." Six other RFQs got matched to wrong but plausible-looking ERP quotations. The operator almost sent one.

**Cached embeddings went stale after a catalog rename.** Old SKU descriptions were being embedded and matched against the renamed catalog. Match scores collapsed.

**A 78-line RFQ took 65 minutes to process.** Each line ran a 20-candidate LLM rerank. No batching. The job ran fine but blocked the worker for an hour.

**The funnel collapsed without the AI being broken.** The system kept classifying, extracting, and matching correctly. But operators stopped producing quotations. Investigation found the dashboard surfaced everything at once — including 248 RFQs older than 60 days — and the operator drowned in stale items.

---

## 7. How it was fixed

- **Budget cap blast radius reduced.** The cap is now per-feature, with a dashboard widget showing "today's used / cap" in red when above 80%. Caps were raised 5× after measuring actual cost (still under $1/day at peak).
- **Quota errors auto-retry after 1 hour** instead of locking permanently. The lock now has a TTL and a "reason: quota" tag.
- **Linker stop-words list.** "Limited," "Co.," "Trading," "Establishment," "Saudi," "International," "United" no longer count as identifying tokens. Matching now requires at least one ≥4-character non-stopword token to overlap. Verified against 10 known-good and 2 known-bad pairs before deploy.
- **Embeddings invalidate on catalog change.** A trigger sets a flag on the variant; the next embedding job for that variant repopulates. Stale embeddings can no longer linger past the next product update.
- **Concurrency on the LLM rerank step** with a small connection-pool limit. The 78-line RFQ now finishes in ~12 minutes.
- **A "ready-to-quote" filter** showing only RFQs where ≥70% of line items are auto-matched and the customer hasn't been quoted yet. The operator opens that filter and works it.

---

## 8. What I'd improve today

- **Drop the JSON-array embeddings, move to pgvector.** Cosine in JS for 3,500 vectors is fine, but the matching path would be 10–20× faster and more memory-efficient.
- **Replace per-line rerank with a single batched call.** 80 lines → 1 LLM call instead of 80, using a structured table format. Costs less, finishes faster, more globally consistent.
- **Stop using gpt-4o-mini for classification.** Replace with a small fine-tuned classifier, or even a regex+heuristic gate for the obvious cases (auto-replies, newsletters, ariba notifications). 60% of LLM calls are deciding things a 100-line ruleset would decide for free.
- **Activate the reminder cron.** The schema supports per-RFQ reminders but only ~2% of RFQs ever got one. The cron exists; the thresholds are wrong.
- **Operator throughput is the bottleneck, not AI quality.** 1,322 lines auto-match cleanly each month, but only 27 of those RFQs ever get a quotation produced. The next investment isn't in matching — it's in operator UX.

---

## 9. By the numbers (107 days of production)

| Metric | Value |
|---|---|
| Inbound emails received | 3,449 |
| RFQs created | 570 |
| RFQs with at least one ≥85 match | 257 |
| Operator-produced quotations | 30 |
| Quotations actually sent | 7 |
| Quotations won | 1 |
| Total AI cost | **$5.01** |
| AI cost per RFQ | $0.0088 |
| Cache hit rate | 71% |
| AI calls (success / skipped / error) | 7,731 / 3,068 / 1,364 |
| Auto-match rate at score ≥ 70 | 34% of all line items |
| Median time-to-quote (when produced) | 1.2 days |
| IN_REVIEW backlog over 60 days old | 248 |

The mismatch in that last block is the most useful thing the system surfaces. The AI gets 34% of line items into auto-match territory — but only 4.7% of RFQs get a quotation produced. That tells you exactly where the bottleneck is, and it's not the AI.

---

## 10. Stack

- **Runtime:** Next.js (App Router) on a Linux VM
- **DB:** PostgreSQL 14
- **AI:** gpt-4o-mini for classification/extraction/rerank, text-embedding-3-small (1,536d) for vector search
- **Job runner:** Postgres-backed (no Redis, no Kafka)
- **ERP integration:** XML-RPC over HTTPS, read-only
- **Email:** IMAP poll + outbound SMTP
- **PDFs:** Server-rendered React component → Chrome headless

---

## 11. Screenshots

### Dashboard

The main operator view. Each row is an RFQ with status, customer, line count, and an aggregate match score. Color-coded badges flag stale items, missing matches, and recent inbound activity.

![Dashboard](assets/dashboard.png)

### Match detail

Line-item match view. For each row in the customer's RFQ, the system shows the chosen variant, alternate candidates, the AI's rationale (per-spec breakdown), and an override button. Locked decisions feed back into the matching model.

![Match detail](assets/match-detail.png)

### ERP linker

Surfaces existing quotations from the same customer in the ERP, with confidence scores and the reasons each match fired (customer name similarity, product overlap, date proximity). Read-only — the system never writes back.

![ERP linker](assets/erp-linker.png)

### Catalog gaps

Aggregate view of items customers asked for but the catalog couldn't match. Repeated patterns from a single customer (BOQ projects) are highlighted. Multi-customer demand for the same item is the strongest signal to add a SKU.

![Catalog gaps](assets/catalog-gaps.png)

### AI usage

Daily AI cost and call breakdown. The flat-near-zero line is the point — gpt-4o-mini is functionally free at this volume. The "skipped reasons" table is where silent failures get caught: 1,339 emails were dropped due to a daily budget cap that's now been raised.

![AI usage](assets/ai-usage.png)

### Funnel

End-to-end conversion: emails → RFQs → matched lines → quoted → won. The narrowing from "matched" to "quoted" is where the real-world bottleneck lives. The "ready-to-quote" queue at the bottom is the easy-win list.

![Funnel](assets/funnel.png)

---

## 12. Notes for reviewers

- All names, customer identifiers, and IDs in the screenshots are sanitized or placeholder. The shape of the data is real.
- The project has been running for 107 days. The decisions documented above are post-experience, not pre-design — most of them came from things that broke.
- The total AI bill ($5.01) is the strongest single argument for using gpt-4o-mini-class models for this kind of pipeline. The interesting cost is operator time.
