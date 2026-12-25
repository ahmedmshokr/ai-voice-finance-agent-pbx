# AI Voice Finance Manager & Sales Agent for Asterisk PBX

**Call a phone number, ask your ERP a question in spoken Egyptian Arabic, and get a checked answer out loud.**

Two AI voice agents that live inside an on-premises phone system. One is the finance manager the business owner phones for sales, balances, stock and profit. The other is the sales agent that answers customers, calculates quotes and takes orders. Both are run from one dashboard, installed with one command, and built for the way people really speak on a mobile line.

> The source code is private. This page describes the system, its architecture and the engineering behind it.

---

## What it does

### The finance manager
- Answers live questions about sales, profit, cash, banks, receivables, payables, cheques, expenses and stock, straight from the company ERP
- Sends full PDF or Excel reports to the caller's WhatsApp, in properly shaped right-to-left Arabic
- Makes calls on request: phones a contact, delivers the message, then calls back with the reply
- Watches sales invoices and flags the odd ones: sold below cost, unusual discount, possible duplicate
- Sends 19 ready-made scheduled reports, each one computed in code and cross-checked before it goes out
- Answers typed questions and voice notes on WhatsApp, and controls the office display screen by voice

### The sales agent
- Answers customers on GSM and landline lines, quotes prices and calculates sheet sizes and totals
- Records orders and callback requests, and notifies the sales team on WhatsApp
- Hands the call to a person when the customer asks

### The dashboard
- Live calls, transcripts, recordings, orders, campaigns, SIM and line status, users and permissions
- Voices, models, prompts, schedules, limits and API keys, all changed from the browser

---

## Architecture

```mermaid
flowchart LR
  C[Caller<br/>GSM or landline] --> P[Asterisk PBX]
  P -->|AudioSocket + FastAGI| V[Voice bridge<br/>Python asyncio]
  V <-->|WebSocket audio| L[Realtime voice model<br/>OpenAI or Gemini]
  L -->|delegates the question| R[Reasoning model<br/>+ tools]
  R --> G[Read-only ERP gateway<br/>Flask on IIS]
  G -->|SELECT only| D[(SQL Server ERP)]
  R --> K[Number checks<br/>in code]
  K --> L
  R --> W[WhatsApp<br/>PDF and Excel]
```

A fast voice model holds the conversation while a separate reasoning model picks the report, reads the data and returns the answer. The caller keeps hearing a natural conversation while the work happens behind it.

---

## The hard part: numbers you can trust

A language model that sounds confident and gets a figure wrong is worse than no assistant. Most of the engineering went into this.

- **The model never does the arithmetic.** Totals, comparisons and percentages come from the gateway or a calculator tool.
- **Every written figure needs a source.** Numbers in a report that no tool returned are detected and sent back for correction.
- **Spoken amounts are checked too.** The system parses amounts spoken in Arabic, compares them with the ERP results, and corrects the agent during the call.
- **Reports check themselves.** Rows must add up to the total, and key figures are read a second way. A report that doesn't add up is not sent.
- **Independently verified.** On a synthetic company, the scheduled reports were recomputed from raw ledger rows with separate code: 936 comparisons across 11 dates, zero differences.

## Security

- Read-only by design: a SELECT-only gateway, a database role that denies writes, and sensitive columns blocked in SQL Server
- The gateway accepts requests from the PBX only, with a secret key
- Only registered phone numbers reach the finance agent; everyone else is disconnected before it answers
- Services run as separate unprivileged users, and the dashboard can replace API keys but never read them
- People the agent phones are told it is an automated assistant, and that call has no access to company data

## Engineering highlights

- Real-time audio bridge with jitter buffering, barge-in, silence trimming and automatic fallback between AI providers
- Arabic name matching that survives phone-quality speech and spelling variants
- Arabic PDF and Excel generation written from scratch, with no external libraries
- One-command installer that runs 11 test suites first, takes a backup, and rolls back by itself if any step fails
- A fake company, a fake PBX and fake AI providers, so the whole system is tested offline at no cost
- Small footprint: the PBX side needs one external Python package

## Tech stack

**Voice and telephony:** Asterisk, Issabel, AudioSocket, FastAGI, GSM gateways, SIP<br>
**AI:** OpenAI realtime voice and reasoning models, Google Gemini Live, function calling<br>
**Backend:** Python, asyncio, WebSockets, Flask, SQL Server, IIS<br>
**Frontend:** Vanilla JavaScript, right-to-left responsive UI<br>
**Integrations:** WhatsApp Cloud API, Telegram, digital signage<br>
**Operations:** systemd, Bash, PowerShell, automated backups

## Author

**Ahmed Shokr**, contact center and voice AI engineer · [LinkedIn](https://www.linkedin.com/in/ahmedshokr99/)

---

© 2026 Ahmed Shokr. All rights reserved. The source code is not published.
