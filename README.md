<p align="center">
  <img src="docs/hero.png" alt="ControlIA: multi-agent sales assistant for an edible-oil distributor" width="100%">
</p>

# ControlIA: AI sales assistant that runs a distributor's daily operation from chat

Built from my own job. I was a salesperson at an edible-oil distributor in Bogotá, Colombia, and I built ControlIA to run my daily work from my phone. The company kept using it, and it grew from a command bot into a multi-agent assistant.

## The problem

A field salesperson at a distributor juggles clients, visit routes, orders, deliveries, collections and stock, and most of it lived in notebooks, spreadsheets and WhatsApp chats. Writing a quotation, checking who owed money or planning the day's visits meant stopping the sales work to do paperwork.

## What I built

- **Sales and CRM from the chat.** Register clients and visit notes, create and repeat orders, mark deliveries and payments, and see the commercial pipeline, all from Telegram.
- **Documents in seconds.** Quotations, delivery notes (remisiones) and dispatch documents come back as PDF in the same chat, and exports as Excel.
- **Daily visit routes.** The assistant groups clients by area, plans the day's prospecting and delivery routes, and finds nearby businesses to prospect.
- **Money under control.** Cash flow, accounts receivable with aging, overdue clients, margins per product and monthly sales goals.
- **Proactive alerts.** A scheduled check warns about low stock, overdue invoices and orders not yet dispatched.
- **Voice and photos (v2).** Send a voice note and it is transcribed and acted on; send a photo of an invoice and it is read and recorded.

## How it evolved

| | v1: command bot | v2: multi-agent assistant |
|---|---|---|
| **How you use it** | Telegram commands (`/vender`, `/cobrar`, `/ruta_pie`, ...) and a Telegram Mini App | Plain language by text, voice or photo, on Telegram and WhatsApp |
| **Brain** | Rules and forms, no LLM in the loop | A supervisor agent that routes each request to 10 specialist agents |
| **Stack** | Python 3.11, pyTelegramBotAPI, PostgreSQL, scikit-learn for route clustering, ReportLab for PDFs | Node.js 22, VoltAgent, Vercel AI SDK, PostgreSQL + Prisma + pgvector, Whisper |
| **Code** | [`v1-bot-python/`](v1-bot-python) | [`controlia-agent/`](controlia-agent) |

v1 proved the workflow with real daily use. Its limit was that every new need meant a new command to learn, so v2 moved to a conversational interface where the salesperson just says what they need.

## v2 architecture

A **supervisor** agent understands each message and delegates to the right specialist. Agents share a PostgreSQL database and a semantic memory (pgvector) so the assistant remembers client preferences across conversations.

| Agent | What it does |
|---|---|
| **CRM** | Clients, visit notes, visit days, pipeline |
| **Sales** | Orders, prices, delivery notes, payments |
| **Inventory** | Stock, low-stock alerts, valued inventory |
| **Finance** | Income statement, cash flow, receivables aging, profitability, reading invoice photos |
| **Document** | Quotations and reports as PDF and Excel |
| **Content** | Social media posts and newsletters about the products |
| **Context** | Long-term memory: client preferences and buying patterns |
| **Research** | Web search for market prices and competitors |
| **Routing** | Geocoding, route optimization, plan of the day |
| **Notifications** | Overdue clients, demand forecast, reminders, WhatsApp messages |

**Design choices**

- **Cost-aware model routing.** The supervisor runs on a stronger model because routing quality is critical; high-volume specialist agents run on fast, cheaper models, with automatic fallback across providers.
- **Data isolation per seller.** Every query is scoped to the seller who sent the message (`guardrails/tenant-isolation.ts`).
- **Agents only act inside the business.** Each agent has a fixed set of tools over the business data; none of them can run commands or change code on the host.

## Repository layout

```
ControlIA/
├── controlia-agent/   v2: multi-agent assistant (VoltAgent, Node.js 22)
│   ├── src/agents/    supervisor + 10 specialist agents
│   ├── src/tools/     tools per domain (sales, finance, routing, ...)
│   ├── src/adapters/  Telegram and WhatsApp
│   └── prisma/        database schema
├── v1-bot-python/     v1: Telegram command bot (Python)
└── docs/
```

## Running it

**v2** (Node.js 22, PostgreSQL with pgvector, an OpenAI key and a Telegram bot token):

```bash
cd controlia-agent
npm install
npx prisma generate
npm run dev
```

**v1** (Python 3.11, PostgreSQL, a Telegram bot token):

```bash
cd v1-bot-python
pip install -r requirements.txt
python bot.py
```
