# AI Invoice PDF to Bookkeeping Ledger (Free n8n Workflow)

Automate invoice & receipt data entry in **under 3 minutes**. This lightweight 9-node **n8n** workflow watches Gmail for incoming PDF invoices, extracts structured accounting fields using `gpt-4o-mini` with a strict JSON normalizer, logs every row cleanly into Google Sheets, and fires an automatic finance alert email whenever an invoice is `>= $1,000`.

![n8n AI Invoice Bookkeeping Workflow](01_invoice_bookkeeping_canvas.png)

## What It Does
1. **Gmail Trigger** watches incoming emails matching `has:attachment filename:pdf (invoice OR receipt)`.
2. **Extract From File** parses raw text directly from the PDF attachment (no third-party OCR SaaS required).
3. **Basic LLM Chain (`gpt-4o-mini`)** extracts structured fields:
   - `vendor`, `invoice_number`, `invoice_date`, `due_date`
   - `subtotal`, `tax`, `total_amount`, `currency`, `category`
4. **JavaScript Normalizer (`Code` node)** strips markdown fences, parses numeric values safely so malformed LLM responses never break your sheet, and flags `needs_approval = true` when `total_amount >= 1000`.
5. **Google Sheets Append** logs every normalized invoice row to your ledger.
6. **High-Value Guard (`IF` + Gmail)** sends an instant approval alert email for invoices `>= $1,000`.

## Files Included
- [`01_ai_invoice_pdf_to_bookkeeping.json`](01_ai_invoice_pdf_to_bookkeeping.json) — Import-ready n8n workflow (compatible with n8n Cloud & self-hosted n8n).
- [`Invoices_Ledger_Template.csv`](Invoices_Ledger_Template.csv) — Matching Google Sheets starter template with pre-configured column headers.

## 3-Minute Quick Start
1. Open your **n8n** workspace (Cloud or self-hosted Docker).
2. Click **Add Workflow → `...` (top right) → Import from File** and select `01_ai_invoice_pdf_to_bookkeeping.json`.
3. Create a new Google Sheet → **File → Import → Upload** `Invoices_Ledger_Template.csv`.
4. Copy the Spreadsheet ID from your Google Sheet URL and select your **Gmail OAuth2**, **Google Sheets OAuth2**, and **OpenAI API** credentials inside the highlighted nodes.
5. Click **Test Workflow**, confirm the row lands in your sheet, and toggle **Active**.

---

## Want the Complete 5-Workflow Business Ops Pack?
This free workflow is **Workflow #1** from the **[AI Business Ops Pack for n8n](https://shivapanda0.gumroad.com/l/ai-business-ops-n8n)** — a plug-and-play bundle with **5 production-ready n8n workflows + 5 matching Google Sheets templates + Quick Start Guide**:

1. **AI Invoice PDF → Bookkeeping Ledger** *(included free above)*
2. **AI Lead Enricher, ICP Scorer & Cold Email Drafter** *(scrapes prospect websites, scores ICP 1–10, logs CRM, saves safe Gmail Drafts)*
3. **24/7 AI Customer Support Agent (Zero-Cost Google Sheets KB)** *(embeddable chat widget with conversation memory + human email escalation — zero Pinecone fees)*
4. **Daily Competitor & Industry AI Briefing** *(weekday 8 AM RSS monitor, 24h deduplicator, executive summary email)*
5. **Meeting Transcript → Action Items & Follow-Up Draft** *(Fireflies/Fathom/Otter/Zoom webhook → owner-assigned Google Sheet tasks + client recap Gmail draft)*

👉 **[Get the full 5-Workflow Pack here](https://shivapanda0.gumroad.com/l/ai-business-ops-n8n)** *(use code `EARLY50` at checkout if still active for 50% off)*
