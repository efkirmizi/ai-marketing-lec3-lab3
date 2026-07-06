# AI Marketing Course — Lab 3: Comparing Responses With & Without Document Context (RAG)

**Unit 04 · Chapter 2: Prompt Engineering Basics**

A hands-on lab showing **why RAG (Retrieval-Augmented Generation) is needed**: ask the same
company-specific questions **without** documents (the AI hedges or hallucinates) and then **with**
documents attached (answers become specific, cited, and verifiable), then compare.

## Contents

- **[Lab3_RAG_Worked_Example.md](Lab3_RAG_Worked_Example.md)** — completed worked example for all four steps:
  - Step 1 — Baseline: ask without documents
  - Step 2 — Grounded: ask the same questions with documents
  - Step 3 — Compare the two results (5 criteria)
  - Step 4 — Build a 3–5 slide visual presentation (+ ready-to-paste Gemini prompt)
- **[step4_presentation.html](step4_presentation.html)** — the Step 4 deck as a self-contained, clickable 5-slide file (open in any browser).
- **[practice_docs/](practice_docs)** — the three documents to attach in Step 2 (fictional *BrightDesk* SaaS):
  - `Doc1_BrightDesk_Pricing.md` — plans, prices, billing, trial
  - `Doc2_BrightDesk_Refund_and_Cancellation.md` — 14-day rule, cancellation terms
  - `Doc3_BrightDesk_SLA_and_Support.md` — uptime guarantees, service credits, support targets

## How to run it live
1. **Step 1:** open a **fresh chat per question** and ask the three questions with no attachments.
2. **Step 2:** attach the three `practice_docs/` files and ask again, saying *"answer only from the
   attached documents and cite them."*
3. **Step 3:** score both runs on Accuracy, Specificity, Grounding, Hallucination Risk, Trustworthiness.
4. **Step 4:** paste the Step-4 prompt from the worked example to generate the deck.

## Key takeaway

An ungrounded AI answer carries the **same confidence whether right or wrong**. For prices, policies,
and compliance, **grounding the answer in your documents (RAG)** is what makes it trustworthy.
