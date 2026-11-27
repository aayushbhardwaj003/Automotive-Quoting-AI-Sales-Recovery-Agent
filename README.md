# Yards & Parts AI Agent

**B2B Automotive Parts Quoting, Fitment Matching & AI Sales Recovery Platform**

Yards & Parts AI Agent is a full-stack web platform and AI sales assistant built for automotive salvage yards and B2B parts distributors. It automates the entire workflow from **17-character VIN decoding** and **Hollander Interchange** part matching to **LTL freight** estimation, formal **ReportLab PDF** quoting, and **omnichannel follow-ups** across **Voice, SMS, and Email**.

---

## Key Features

1. **VIN Validation & Live NHTSA Decoding**
   - Validates 17-character VINs using **US 49 CFR Part 565** and **ISO 3779** rules (check-digit verification and disallowed character checks for `I`, `O`, `Q`).
   - Queries the live **NHTSA vPIC API** to extract year, make, model, trim, engine displacement, cylinders, transmission, and drivetrain, caching decoded records in **SQLite** with offline demo fallback.

2. **Hollander Interchange & Fitment Scoring**
   - Matches decoded vehicle specs against **Hollander Interchange** rules and assigns fitment confidence scores (`95% Verified Compatible`, `75–80% Potential Match`, `55% Requires Review`, `20% Insufficient Data`) with evidence logs.

3. **Dynamic Pricing, Margin Safeguards & LTL Freight**
   - Calculates cost markups, gross margin advisories, refundable core deposits, commercial discounts, handling fees, and taxes.
   - Estimates US shipping zones (Zones 2–8) using 3-digit ZIP code prefixes, dimensional vs. actual weight, fuel surcharges (`12.5%`), hydraulic liftgate (`$65`), residential, and oversize fees.

4. **Formal B2B PDF Quote Generation**
   - Generates itemized, print-ready B2B PDF quotations (`Quote_YP-XXXX-XXXX.pdf`) using **ReportLab**, complete with decoded vehicle specs, Hollander codes, fitment status, pricing breakdown, and warranty terms.

5. **Bilingual AI Voice, SMS & Web Chat Agent (English / Spanish)**
   - **2-Way AI Voice Agent**: Uses **Twilio Voice** (Neural TTS via `Polly.Matthew-Neural` and `Polly.Lupe-Neural`) and **Google Gemini Flash-Lite** (`gemini-flash-lite-latest`) to hold natural phone conversations, answer questions, handle silences, and negotiate up to a **4% trade discount** within strict commercial guardrails.
   - **13 Objection Battlecards**: Detects common buyer concerns (mileage, compression testing, freight timelines, warranty, fitment, pricing, returns, etc.) via regex patterns and responds consistently across Voice, SMS, and Email.
   - **Web Chat Assistant**: Extracts VINs, checks Hollander fitment, estimates LTL freight, and links to PDF quotes directly in chat.

6. **Automated Recovery Cadences & CRM Sync**
   - **3-Touch Lead Cadence**: Uses **APScheduler** (running every 15 minutes) to send scheduled follow-ups: **Day 0 Voice Call**, **Day 2 SMS**, and **Day 5 Email** with PDF quote attachment—automatically canceling pending touches on reply or opt-out (`STOP`/`ALTO`).
   - **4-Stage Cart Abandonment Mailer**: Sends automated recovery emails via **Gmail SMTP** on **Day 0**, **Day 3**, **Day 4** (unlocking the `YARDS4` 4% trade discount coupon), and **Day 6** (final call).
   - **CRM & Webhook Integration**: Logs all Voice, SMS, and Email turns in a unified **SQLAlchemy** timeline, syncs deal stages and notes with **Zoho CRM API (OAuth2)**, and sends **HMAC-SHA256** signed outbound CRM webhooks.

7. **Catalog ETL Pipeline & Web Dashboards**
   - **Pandas / OpenPyXL ETL**: Cleans raw multi-model Excel spreadsheets into **659 categorized inventory items** (`data/parts_cleaned.csv`) and flags **108 high-priority drivetrain/mechanical cadence targets** (`data/cadence_targets.csv`) in SQLite.
   - **3 TailwindCSS Dashboards**: VIN Quoting Engine (`/quoting`), Sales Rep Cockpit (`/dashboard/rep`), and Follow-up Automation Monitor (`/dashboard/auto-mailer`).

---

## Tech Stack

- **Backend & Scheduling:** Python, FastAPI, Uvicorn, SQLAlchemy, SQLite, APScheduler, Pydantic, HTTPX
- **AI & Telephony:** Google Gemini Flash-Lite API, Twilio Programmable Voice (TwiML) & SMS
- **Documents & Data:** ReportLab (PDF), Pandas, OpenPyXL, Gmail SMTP (`smtplib`)
- **Integrations:** NHTSA vPIC API, Zoho CRM REST API v3 (OAuth2), HMAC-SHA256 Webhooks, Cloudflare Tunnel
- **Frontend:** HTML5, TailwindCSS, Jinja/Static Templates

---

## Project Structure

```text
yards-parts-ai-agent/
├── app/
│   ├── main.py                      # FastAPI routes, webhooks, scheduler & UI endpoints
│   ├── cadence_engine.py            # 3-touch follow-up orchestration & lead state transitions
│   ├── battlecards.py               # 13 regex-triggered buyer objection scripts
│   ├── voice_dialogue.py            # Bilingual Twilio Voice state machine & post-call recaps
│   ├── comms/
│   │   ├── twilio_voice.py          # Outbound Twilio Voice call launcher
│   │   ├── twilio_sms.py            # Twilio SMS sender & bilingual templates
│   │   ├── email_client.py          # Gmail SMTP HTML email builder with PDF attachment
│   │   ├── cart_auto_mailer.py      # 4-stage cart abandonment recovery engine (Days 0, 3, 4, 6)
│   │   └── pdf_generator.py         # Cadence quote PDF generator
│   ├── crm/
│   │   ├── zoho_client.py           # Zoho CRM v3 OAuth2 client (deals & activity notes)
│   │   └── webhook_dispatcher.py    # HMAC-SHA256 signed outbound CRM webhook dispatcher
│   ├── models/
│   │   └── db.py                    # SQLAlchemy ORM models & SQLite setup
│   └── services/
│       ├── vin_service.py           # ISO 3779 VIN validator & NHTSA vPIC API decoder
│       ├── hollander_service.py     # Hollander Interchange fitment & confidence scoring
│       ├── pricing_service.py       # Markup, margin safeguards, core deposits & tax engine
│       ├── freight_service.py       # Zone-based LTL/parcel freight & liftgate calculator
│       ├── pdf_quote_service.py     # Formal B2B ReportLab PDF quotation generator
│       ├── quote_manager.py         # End-to-end quote workflow & DB persistence
│       ├── gemini_voice_service.py  # Google Gemini Flash-Lite voice reasoning engine
│       └── web_chat_service.py      # Bilingual storefront web chat assistant
├── data/
│   ├── master_parts_catalog.xlsx    # Consolidated parts catalog workbook
│   ├── parts_cleaned.csv            # 659 cleaned & categorized inventory items
│   ├── cadence_targets.csv          # 108 high-priority mechanical parts for follow-up
│   └── raw_excel_models/            # Model-specific raw Excel inventory files
├── scripts/
│   ├── import_parts.py              # Excel-to-CSV cleaning, categorization & battlecard tagging
│   ├── seed_parts_to_db.py          # Seeds cleaned CSV catalog into SQLite
│   ├── setup_zoho_crm.py            # Zoho CRM field setup helper
│   ├── verify_connections.py        # Verifies Twilio, Zoho & SMTP connectivity
│   └── zoho_get_token.py            # OAuth2 token helper for Zoho CRM
├── templates/
│   ├── quoting_engine.html          # VIN to Hollander B2B Quoting Engine UI
│   ├── dashboard_rep.html           # Sales Rep Cockpit UI
│   ├── dashboard_auto_mailer.html   # 4-stage Cart Recovery Monitor UI
│   └── landing.html                 # Platform overview page
├── run.py                           # Local Uvicorn launcher
├── run_services.py                  # Cloudflare Tunnel + Uvicorn launcher for live webhooks
├── requirements.txt                 # Python dependencies
└── .env.example                     # Environment configuration template
```

---

## Quick Start

### 1. Prerequisites
- Python 3.10+
- Git

### 2. Installation
```bash
git clone https://github.com/aayushbhardwaj003/yards-parts-ai-agent.git
cd yards-parts-ai-agent

python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Environment Setup
Copy `.env.example` to `.env` and fill in your API keys:
```bash
cp .env.example .env
```

| Variable | Description |
| :--- | :--- |
| `GEMINI_API_KEY` | Google Gemini API key for live voice reasoning |
| `GEMINI_MODEL` | Gemini model ID (default: `gemini-flash-lite-latest`) |
| `TWILIO_ACCOUNT_SID` | Twilio Account SID for Voice & SMS |
| `TWILIO_AUTH_TOKEN` | Twilio Auth Token |
| `TWILIO_PHONE_NUMBER` | Twilio outbound phone number |
| `GMAIL_USER` / `GMAIL_APP_PASSWORD` | Gmail credentials for SMTP quote & cart emails |
| `ZOHO_CLIENT_ID` / `ZOHO_CLIENT_SECRET` / `ZOHO_REFRESH_TOKEN` | Zoho CRM OAuth2 credentials |
| `CRM_WEBHOOK_URL` / `CRM_WEBHOOK_SECRET` | Outbound webhook endpoint and HMAC-SHA256 secret |
| `DATABASE_URL` | SQLAlchemy database URL (default: `sqlite:///./cadence.db`) |
| `TWIML_BASE_URL` | Public HTTPS tunnel URL for Twilio webhooks |

### 4. Initialize Data & Run
```bash
# Clean Excel catalog and seed SQLite database
python scripts/import_parts.py
python scripts/seed_parts_to_db.py

# Run locally
python run.py
```

For live Twilio Voice/SMS webhooks via Cloudflare Tunnel:
```bash
python run_services.py
```

---

## Web Interfaces

| Interface | URL | Purpose |
| :--- | :--- | :--- |
| **VIN Quoting Engine** | `http://localhost:8000/quoting` | VIN decode, Hollander fitment check, LTL freight, and PDF quote generation |
| **Sales Rep Cockpit** | `http://localhost:8000/dashboard/rep` | Abandoned quote queue, 1-click Call/SMS/Email, and unified conversation logs |
| **Follow-up Automation** | `http://localhost:8000/dashboard/auto-mailer` | 4-stage automated cart recovery monitor (Day 0, 3, 4 with `YARDS4`, Day 6) |
| **Swagger API Docs** | `http://localhost:8000/docs` | Interactive OpenAPI documentation |

---

## Verification

Check service credentials and external integrations:
```bash
python scripts/verify_connections.py
```
