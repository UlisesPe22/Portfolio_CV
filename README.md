# Hi, I'm Ulises — AI & Data Engineer
📍 Spain · Native Sanish · C2 English (Bilingual) · German B1 (Goethe Certificate) · www.linkedin.com/in/ulises-pérez-espinosa-6a0aa7252 · perez.ulisesernesto@gmial.com
---

## Featured projects
**[Agentic Systems](#1-agentic-systems)** · **[Document AI](#2-document-ai)** · **[RAG](#3-rag)** · **[Data Engineering](#4-data-engineering)** · **[Data Science](#5-data-science)**

---

## 1. Agentic Systems

<table>
<tr>
<td width="50%" valign="top">
<a href="https://youtu.be/vVzuVpTKBU4"><img src="assets/agents-phone.png" alt="Multi-agent system managed from a phone"></a>
<br><b>▶ Multi-agent system on Google Cloud</b>
</td>
<td width="50%" valign="top">
<b>Problem:</b> Users report incidents across four internal business systems. Diagnosing each one meant digging through code and databases by hand.
<br><br>
<b>Solution:</b> Claude Code agents on a Google Cloud VM with access to the systems' codebase and business databases. They triage and diagnose incidents, and the whole system is operated from a phone.
<ul>
<li><b>Read-only safety hook:</b> agents query production data but can never write to it</li>
<li>Private access over Tailscale VPN, no public ports</li>
<li>VM started and stopped on demand to control cost</li>
</ul>
</td>
</tr>
</table>

**Also built at work:** a multi-agent pipeline (analyst → executor → reviewer) that ports modules between systems, saving hours of repetitive work on every migration.

**Stack:** Python · Node.js · SQL · Claude Code · Google Cloud Compute Engine · Tailscale

<details>
<summary><b>Architecture diagram</b></summary>
<br>
<img src="assets/agents-architecture.png" alt="Agents architecture">
</details>

---

## 2. Document AI

<table>
<tr>
<td width="33%" valign="top">
<a href="https://youtu.be/BYZGKN98yRo"><img src="assets/docai-inventory.png" alt="Inventory automation"></a>
<br><b>▶ Inventory automation</b><br><sub>The system end to end</sub>
</td>
<td width="33%" valign="top">
<a href="https://youtu.be/ezJGMuYwTuA"><img src="assets/docai-scans.png" alt="Extraction from paper scans"></a>
<br><b>▶ Extraction from paper scans</b><br><sub>Deep dive into the OCR step</sub>
</td>
<td width="33%" valign="top">
<a href="https://youtu.be/Utjf05tARCg"><img src="assets/docai-ocr-receipts.png" alt="Messy receipts to clean data"></a>
<br><b>▶ Messy receipts → clean data</b><br><sub>OCR on crumpled, rotated and handwritten paper</sub>
</td>
</tr>
</table>

### Inventory automation for a motorcycle dealership group (in production)
**Problem:** One person kept the inventory up to date by typing purchase orders, order confirmations and delivery notes into Excel. Paid units couldn't be reliably matched to the distributor's invoices.

**Solution:** An Intelligent Document Processing pipeline. Staff upload the document, and each motorcycle moves through its lifecycle automatically (purchased → incoming → in stock → sold).
- **Extraction:** pdfplumber for digital PDFs; OCR + vision model for paper scans
- **Structuring:** Gemini extracts models, serial numbers and quantities
- **Validation:** regex rules catch malformed or hallucinated values; anything anomalous is flagged for human review
- **Reconciliation:** serial numbers are matched against existing records, with edit-distance correction for small reading errors
- **Load:** validated data goes into PostgreSQL with a full audit log

**Result:** 300+ documents a month processed with no manual typing · 40+ hours of data entry saved · paid units now reconciled against invoices.

**Stack:** Python · Gemini · pdfplumber · OpenCV · n8n · PostgreSQL · Regex · Docker

### OCR pipeline: messy paper to structured data
Upload a photo or scan, and get back a digital copy that preserves the original layout plus structured JSON/CSV. It uses PaddleOCR (PP-OCR) with orientation and perspective correction, running on a local GPU, and an LLM labels the extracted fields.

**Stack:** Python · PaddleOCR · Gemini · React · TypeScript

---

## 3. RAG

<table>
<tr>
<td width="50%" valign="top">
<a href="https://youtu.be/ibiFNUdPnNs"><img src="assets/rag-product.png" alt="RAG product demo"></a>
<br><b>▶ Product demo</b><br><sub>What the user sees</sub>
</td>
<td width="50%" valign="top">
<a href="https://youtu.be/fxcDE0PeZh0"><img src="assets/rag-architecture.png" alt="RAG architecture review"></a>
<br><b>▶ Architecture review</b><br><sub>For technical viewers</sub>
</td>
</tr>
</table>

### Legal RAG chatbot: GDPR compliance for private clinics
**Problem:** A 600-page corpus of 15 European and Spanish data-protection documents (GDPR, LOPDGDD, AEPD guidance). Clinics need answers grounded in the actual regulation, not an LLM's guesswork.

**Solution:** Documents are cleaned, chunked, embedded with Qwen3-Embedding (1024 dimensions) and stored in LanceDB. For each question the system retrieves the relevant passages, and the LLM answers only from them, with a clickable reference to each source.
- Every answer pairs AEPD guidance with the law articles behind it
- A custom evaluation set measures every retrieval change, one at a time
- Answers in the user's language; the ES/EN interface also translates citations, with "See original"

**Stack:** Python · Qwen3-Embedding · LanceDB · Mistral / Gemini API · React · TypeScript · Docker

---

## 4. Data Engineering

<table>
<tr>
<td width="50%" valign="top">
<a href="https://youtu.be/DJYJvds4Vho"><img src="assets/etl-web-scraping.png" alt="ETL pipeline with web scraping"></a>
<br><b>▶ ETL pipeline with web scraping</b>
</td>
<td width="50%" valign="top">
<b>Problem:</b> Deals on a fast-moving online marketplace are gone within minutes. Checking by hand doesn't scale.
<br><br>
<b>Solution:</b> A 24/7 Python ETL pipeline:
<ul>
<li><b>Extract:</b> concurrent scraping with rate limiting, session reuse and retry with backoff</li>
<li><b>Transform:</b> parsing, cleaning and deduplication; stale listings dropped</li>
<li><b>Validate:</b> custom filter rules</li>
<li><b>Load:</b> SQL database that keeps state between runs, plus instant Telegram alerts</li>
</ul>
</td>
</tr>
</table>

**Stack:** Python · SQL · SQLite · Telegram Bot API · pytest

---

## 5. Data Science

🚧 *Video demos coming soon.*

- **Time-series anomaly detection:** LSTM model detecting anomalies in beehive sensor data
- **NLP topic discovery:** SBERT + UMAP + HDBSCAN compared with TF-IDF + LSA + K-Means on a civic-complaints dataset
