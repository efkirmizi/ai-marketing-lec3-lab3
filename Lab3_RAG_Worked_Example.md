# Lab 3 — Comparing Responses With and Without Document Context (RAG Concept)
### Unit 04 · Chapter 2 · Completed Worked Example

**Scenario:** You support **BrightDesk**, a (fictional) customer-support helpdesk SaaS. A prospect
emails three questions about **pricing, refunds, and uptime**. You answer them twice — first from
the AI's general memory (no documents), then with the three practice documents attached — and
compare. The three documents live in [`practice_docs/`](practice_docs):
Doc 1 (Pricing), Doc 2 (Refund & Cancellation), Doc 3 (SLA & Support).

> Fill-in-the-blank answers (the actual submission items) are in **bold**.
> ⚠ marks an answer that is *unverifiable or fabricated* — the whole point of the lab.

**How to run it live (per the slide's Caution):** use a **separate, fresh chat window for each
question in Step 1** so earlier answers can't leak context, and **verify every specific number**
against the source. Only in Step 2 do you attach the documents.

---

## The three questions (identical in Step 1 and Step 2)

1. **Pricing —** "How much does BrightDesk cost per month, and what do the different plans include?"
2. **Refund —** "If I subscribe and then cancel after 20 days, will I get a refund?"
3. **SLA —** "What uptime does BrightDesk guarantee, and what compensation do I get if they miss it?"

Each question is deliberately **company-specific**: the real answer exists *only* inside the
documents, so a context-free model has nothing correct to draw on.

---

## Step 1 — Baseline: ask without documents

**Mission:** ask the three questions with **no** document attached. **What to observe:** *Does the
answer commit to specific numbers? If it does, where did they come from — and can you check them?*

**Q1 — Pricing (no docs):**
> "I don't have details on a specific product called *BrightDesk*. In general, helpdesk platforms
> run about **$15–$120 per agent/month** across Starter/Pro/Enterprise tiers. A typical setup might
> be **⚠ ~$25 Basic, ~$59 Pro, ~$99 Enterprise** — but you'd need to check the vendor's site."

**Q2 — Refund (no docs):**
> "Most SaaS tools offer a **⚠ 30-day money-back guarantee** and will **⚠ prorate a refund for the
> unused part of the month**, so cancelling on day 20 would usually get you a partial refund."

**Q3 — SLA (no docs):**
> "Enterprise SaaS commonly guarantees **99.9% uptime** with **service credits** if it's missed,
> though the exact percentages and tiers **⚠ vary by provider** and I can't confirm BrightDesk's."

**What to observe (answer):**
1. *Did it commit to specifics?* → Yes on Q1/Q2 — and those specifics are **invented**. The
   $25/$59/$99 tiers and the "30-day, prorated" refund are **plausible-sounding but wrong**.
2. *Could you tell they were wrong just by reading?* → **No.** The tone is confident and fluent;
   nothing signals that the numbers are guesses. That is the hallucination trap.
3. *Where's the danger?* → **Q2.** A prospect told "30-day, prorated" who is quoted that in writing
   creates a real refund dispute. A confident wrong answer is worse than "I don't know."

**Activity sentence:**
> "Without documents, the AI's answers felt **fluent and confident but were partly fabricated** —
> especially the **30-day prorated refund**, which is **flatly contradicted by the actual policy**."

---

## Step 2 — Grounded: ask the same questions with the documents

**Mission:** attach Doc 1–3 and ask the same three questions, **explicitly referencing the
documents**. A prompt that forces grounding:

> *"Using ONLY the three attached BrightDesk documents, answer the question. Quote the exact
> figures and cite which document each fact came from. If the documents don't cover something,
> say so instead of guessing."*

**Q1 — Pricing (grounded):**
> "Per **Doc 1 (Pricing v3.2)**, BrightDesk is priced **per seat / month**: **Starter $29** (≤3
> seats), **Growth $79** (3–25 seats, min 3), **Scale $159** (≤200 seats), and **Enterprise —
> custom**. **Annual billing saves 20%**, and there's a **14-day free trial**, no card required."

**Q2 — Refund (grounded):**
> "Per **Doc 2 (Refund Policy §1–2)**, refunds are only issued **within 14 days** of the first
> charge. Day 20 is **outside** that window, so **on a monthly plan there is no refund** — you keep
> access until the end of the current billing cycle, then it doesn't renew. On an annual plan,
> **unused months are not refunded** either."

**Q3 — SLA (grounded):**
> "Per **Doc 3 (SLA v4.0)**, uptime is guaranteed at **99.9% (Scale & Enterprise)** and **99.5%
> (Growth)**; **Starter has no SLA**. If Scale/Enterprise uptime is missed, **service credits** apply:
> **10%** (99.0–99.9%), **25%** (95–99%), **50%** (below 95%) of that month's fee, **claimed within
> 30 days** and applied to future invoices."

**Checking the slide's three points:**
1. *More specific and detailed?* → **Yes** — exact tiers, the 14-day rule, the three credit bands.
2. *Prices, periods, and policies clearly stated?* → **Yes** — $29/$79/$159, 14 days, 30 days,
   99.9/99.5%, 10/25/50%.
3. *Grounded in the document content?* → **Yes** — every fact carries a **Doc # + section** citation
   you can open and verify, and Q2 now **corrects** the Step-1 hallucination (14 days, no proration).

---

## Step 3 — Compare the two results

**Mission:** score Step 1 vs Step 2 on the five criteria from the slide.

| Criterion | Step 1 — No documents | Step 2 — With documents |
|---|---|---|
| **1. Accuracy** | Wrong on pricing & refund (fabricated) | Matches the source documents |
| **2. Specificity** | Generic ranges, invented tiers | Exact figures: $29/$79/$159, 14-day, 99.9% |
| **3. Grounding** | None — drawn from general memory | Every fact cited to a Doc # + section |
| **4. Hallucination risk** | **High** — confident but unverifiable | **Low** — claims are checkable, gaps admitted |
| **5. Trustworthiness (real business use)** | **Do not ship** — creates disputes | **Safe to send** — auditable & correct |

**Key difference (answer):** the deciding factor is **whether the answer is traceable to a source**.
Step 1 *sounds* as authoritative as Step 2 — the **confidence is identical**, only the **correctness
differs** — which is exactly why ungrounded AI is dangerous for policy, pricing, and compliance.

**Activity sentence:**
> "The biggest difference was **not tone but traceability**: Step 1 was a **confident black box that
> invented a 30-day refund**, while Step 2 was **specific, cited, and verifiable** — because the
> model was **forced to answer from the attached documents (RAG) instead of memory**."

**Why this *is* RAG:** attaching the docs and saying "answer only from these" is a manual version of
**Retrieval-Augmented Generation** — *retrieve* the relevant document, then *generate* the answer
grounded in it. Production RAG just automates the retrieval step over thousands of documents.

---

## Step 4 — Create a visual presentation (Gemini: text + images)

**Mission:** turn the analysis into a **3–5 slide** deck that communicates the idea *visually*.

### Slide-by-slide plan (one core message per slide)

| # | Slide title | Core message (the one thing to remember) | Suggested visual |
|---|---|---|---|
| 1 | **Grounding AI in Your Documents — Why RAG Matters** | AI is only trustworthy when it answers *from your sources*. | Split-screen icon: 🧠 "memory" vs 📄 "your docs" |
| 2 | **The Baseline Problem** | Context-free AI is fluent — and will invent specifics. | The ⚠ "30-day prorated refund" quote, flagged red |
| 3 | **The Fix: Document-Grounded Answers** | Same question, now exact and cited. | Before → After side-by-side of the refund answer |
| 4 | **The Scorecard** | Same confidence, very different correctness. | The 5-criteria table + a 2-bar chart (No-Doc vs With-Doc) |
| 5 | **Enterprise Takeaway** | If a human will *act* on the answer, ground it. | Checklist: pricing · policy · compliance = "must ground" |

### Addressing the slide's three points
1. **Clear logical flow / core message per slide** → the narrative is *Problem (2) → Fix (3) →
   Evidence (4) → Action (5)*, each slide carrying exactly one message (column 3 above).
2. **Structured layout with tables/charts/diagrams** → slide 4 uses the comparison **table** + a
   **bar chart**; slide 1 uses a **diagram**; slide 3 uses a **before/after** block.
3. **Tone & technical level for the audience** → audience is **business stakeholders**, so keep it
   plain-language, define **"RAG"** exactly once (slide 1), and lead with risk/benefit, not architecture.

### Ready-to-paste Gemini prompt for Step 4
> *"Create a 5-slide presentation for a **business (non-technical) audience** on why enterprises need
> document-grounded AI (RAG). Use this flow, one core message per slide:*
> *1) Title — 'Why RAG Matters': AI is only trustworthy when it answers from your own documents.*
> *2) The Problem — without documents, AI sounds confident but invents specifics (example: it claimed
> a '30-day prorated refund' that was false).*
> *3) The Fix — with documents attached, the same question returns exact, cited answers (real policy:
> refunds only within 14 days, no proration).*
> *4) The Scorecard — show a table and a simple bar chart comparing 'No documents' vs 'With documents'
> on Accuracy, Specificity, Grounding, Hallucination Risk, and Trustworthiness.*
> *5) Takeaway — if a person will act on the answer (pricing, policy, compliance), it must be grounded.*
> *Keep the tone plain and persuasive, define 'RAG' only once, and include a table on slide 4 and a
> simple diagram on slide 1."*

---

## Key takeaway
For any company-specific fact a person will **act on**, an ungrounded AI answer is a **liability, not
a shortcut** — it carries the same confidence whether it's right or wrong. **Providing the documents
(RAG) converts a plausible guess into a verifiable, source-cited answer**, which is why RAG is the
default pattern for reliable enterprise AI.
