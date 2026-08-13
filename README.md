## Arsen Bayramov

Python developer — AI agents, Telegram bots, automation.
Pharmacist by training, which makes healthcare and pharma projects a domain I
already know rather than one I have to learn.

I build systems that run in production, not demos. Several services are deployed
on three VPS as systemd units and used daily.

---

### What I work with

**Backend** Python · aiohttp · FastAPI · Flask · asyncio · SQLite · PostgreSQL
**AI / LLM** OpenRouter · tool-calling · vision models · RAG · prompt engineering
**Bots** Telegram Bot API · dialog state · payments · subscriptions
**Data** web scraping · JSON/HTML parsing · retry with backoff · PDF and scan processing
**Infra** Linux · VPS · systemd · Docker · n8n · deploy scripts
**Tooling** Claude Code as a managed layer — custom rules, skills, hooks, MCP servers

---

### Production work

**Document-processing accounting bot**
Turns text, photos, voice messages and PDFs into structured database records.
Scanned invoices are rendered from PDF with `pypdfium2` and parsed by a vision
model through tool-calling — text extraction returns nothing on these files
because they are photographs of paper.
Deduplication runs before aggregation: naive summing inflated real totals by 4.4×
due to reissued receipts and duplicate documents.

**Subscription service with payments**
Sells subscriptions, processes crypto payments, provisions access through an
external panel API, handles renewals and a referral program. Keeps serving users
and preserves their data when upstream services go down.

**Image generation web service**
Flask + Pillow: layered composition, templates, batch generation, LLM-written copy.
100+ images generated and used in live marketplace listings.

**Job radar**
Pulls several public APIs and RSS feeds, filters, scores listings with an LLM
against a candidate profile, pushes matches to Telegram. Handles proxy routing
per source and sources that return empty bodies to async clients.

---

### Portfolio

Seven small projects, each runs with one command and needs no API keys:

| Project | What it shows |
|---|---|
| [api-bridge](https://github.com/Dahharis001/portfolio/tree/main/api-bridge) | FastAPI webhook: validation, transformation, Telegram delivery |
| [excel-automation](https://github.com/Dahharis001/portfolio/tree/main/excel-automation) | Messy CSV → formatted XLSX with 4 sheets and a chart |
| [price-scraper](https://github.com/Dahharis001/portfolio/tree/main/price-scraper) | Catalogue scraper: pagination, delays, retry with backoff |
| [rag-support-bot](https://github.com/Dahharis001/portfolio/tree/main/rag-support-bot) | RAG chatbot with TF-IDF retrieval, works offline |
| [tg-booking-bot](https://github.com/Dahharis001/portfolio/tree/main/tg-booking-bot) | Booking flow with demo mode, no token required |
| [drug-interaction-checker](https://github.com/Dahharis001/portfolio/tree/main/drug-interaction-checker) | 29 drugs, 44 interaction pairs, severity levels |
| [landing-page](https://github.com/Dahharis001/portfolio/tree/main/landing-page) | Responsive landing, plain CSS, native accordion |

---

### Background

Licensed pharmacist (Pyatigorsk Medical and Pharmaceutical Institute, 2018;
residency in Pharmacy Management and Economics, 2019). Five years in pharmacy
retail and pharma marketing before moving into development.

For healthcare and pharma AI projects this is the part that is hard to hire for:
medical terminology, drug interactions and clinical guidelines are not a new
domain I would need to pick up.

---

### Contact

Telegram [@arsbay](https://t.me/arsbay) · bajramovarsen1@gmail.com
Russian native · English fluent written, basic spoken — I prefer async written work.
