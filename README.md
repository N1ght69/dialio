# Dialio — AI Cold Calling Platform

> AI-powered outbound calling platform for B2B sales teams. The agent calls prospects, holds natural conversations, qualifies leads, and automatically sends follow-up emails — all without human involvement.

**Live demo:** https://ai-call-agent-production-27dd.up.railway.app

---

## What it does

Dialio lets sales teams deploy an AI voice agent that makes outbound cold calls on their behalf. The agent:

- Calls prospects and holds a natural conversation in their language
- Handles objections, answers questions, and tries to book a demo
- After the call, AI analyses the transcript and tags the outcome
- Automatically sends a personalised follow-up email via the user's Gmail

---

## Features

- **AI voice calls** — powered by Claude Haiku (Anthropic) for conversation, Google Cloud TTS for voice
- **11 languages** — English (US/UK), Lithuanian, Latvian, Estonian, Polish, German, French, Spanish, Italian, Russian
- **Real-time dashboard** — live call transcript, call history, analytics
- **AI outcome detection** — classifies each call as interested, demo booked, callback requested, not interested, or no answer
- **Interest scoring** — 1–10 score per call based on conversation analysis
- **Automated follow-up emails** — Claude drafts a personalised email, sent automatically via Gmail OAuth
- **Multi-tenant SaaS** — each customer has their own agent, call history, and billing
- **Admin panel** — platform stats, user management, GDPR erasure tool
- **Stripe billing** — Starter (€49/mo), Pro (€149/mo), Agency (€499/mo)

---

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Node.js + Express |
| Database | SQLite (better-sqlite3) |
| AI conversation | Claude Haiku (Anthropic API) |
| Voice synthesis | Google Cloud Text-to-Speech |
| Phone calls | Twilio Voice |
| Email | Gmail API (OAuth 2.0) |
| Payments | Stripe |
| Auth | JWT + bcrypt |
| Security | Helmet.js, express-rate-limit, express-validator |
| Hosting | Railway |

---

## How a call works

```
User enters prospect details
        ↓
Twilio dials the number
        ↓
Prospect picks up → Google TTS plays opening line
        ↓
Prospect speaks → Twilio STT transcribes
        ↓
Claude generates reply → Google TTS speaks it
        ↓
Conversation continues until goodbye
        ↓
Claude analyses transcript → outcome + interest score
        ↓
Follow-up email drafted and sent via Gmail
```

---

## Use case

Built specifically for **Baltic and Eastern European B2B sales teams** — the first AI calling platform with native support for Lithuanian, Latvian, and Estonian. Most US-based competitors (Apollo, Outreach, Salesloft) do not support these languages.

Target customers: sales agencies, SaaS companies, and B2B businesses in Lithuania, Latvia, Estonia, and Poland.

---

## Compliance

- GDPR-compliant (Privacy Policy, Terms of Service, Data Processing Agreement)
- 90-day automatic data retention
- GDPR right to erasure tool in admin panel
- Consent checkbox at signup
- Cookie consent banner

---

## About

Built by **Ignas** — a 16-year-old developer from Vilnius, Lithuania.

- GitHub: https://github.com/N1ght69
- Live platform: https://ai-call-agent-production-27dd.up.railway.app

---

*This repository contains the public project overview. The full source code is in a private repository.*
