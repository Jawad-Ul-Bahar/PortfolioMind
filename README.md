# 🤖 PortfolioMind — AI Portfolio Assistant

**Jawad Ul Bahar | Full-Stack AI Developer | Python • React • AI Automation | SQL & MongoDB**

🌐 **Try PortfolioMind live on my portfolio:** [https://jawadulbahar.vercel.app](https://jawadulbahar.vercel.app)

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Retrieval](https://img.shields.io/badge/Knowledge%20Retrieval-BM25-7c5cff)](#how-it-works)
[![Tests](https://img.shields.io/badge/Tests-26%20Passing-brightgreen)](#proof)
[![Private Source](https://img.shields.io/badge/Source-Private%20%C2%B7%20On%20Request-orange)](#source-code)

PortfolioMind is a reusable AI assistant **built from Jawad Ul Bahar's
real curated portfolio knowledge**. Visitors ask about his skills, flagship projects, services,
education, and hiring process — and get fast, honest answers from verified
knowledge, never invented claims. It captures leads with a built-in Hire form
and embeds into any website with **one script tag**.

![PortfolioMind on Jawad's portfolio](screenshots/01-portfolio-hero.png)

## 🎬 Demo video

**[▶ Watch the full demo](portfoliomind-demo.mp4)** — slow walkthrough asking
real portfolio questions: who Jawad is, his strongest skills, ClientHunter,
AssureX accuracy (honest 92% on the synthetic test set), pricing, hiring,
the honest fallback, and lead capture.

![PortfolioMind answering](screenshots/02-chat-answers.png)

## ✨ Features

| Feature | What it does |
|---|---|
| 🧠 Curated portfolio knowledge | 135 curated knowledge entries (Python engine): signature, skills, projects, services, education, hire flow |
| 🛡️ Honest fallback | Unknown questions get a clear "no verified information" — never made-up answers |
| ⚡ Millisecond replies | In-memory BM25-style retrieval with synonym expansion, no paid API needed |
| 💬 Conversational UI | Premium dark widget, typing indicator, suggestion chips, follow-ups, clickable links |
| 🎯 Lead capture | Hire form with validated phone/email, stored locally |
| 🔌 One-tag embed | `<script src=".../static/widget.js" data-api="..."></script>` on any website |
| ♻️ Reusable engine | Change `knowledge.json` → same bot serves any business, zero code changes |
| 🤖 Optional LLM generation | `LLM_API_KEY` (OpenAI-compatible) generates replies from retrieved passages, auto-fallback |

![Lead capture](screenshots/03-lead-capture.png)

## How it works

```
Visitor question → synonym expansion → BM25 ranking over knowledge.json
→ confidence + coverage check → verified answer (or honest fallback)
→ suggestion chips + lead capture
```

## Proof

- **26/26 tests passing** (Python engine) — identity, skills, projects, honest accuracy,
  hire flow, pricing, links, fallback, follow-ups, response time, no stale branding
- Live-verified answers for every advertised question class
- Ships with `run.bat` + a complete How to Run guide with exact pinned versions
  (Python 3.12.3, FastAPI 0.115.6, Uvicorn 0.34.0, Pydantic 2.10.4, HTTPX 0.28.1)

## Source code

The full source is **private and available on request** for clients and
employers — this showcase is the public proof. Want a PortfolioMind-style
chatbot built from *your* business information? Jawad works **demo-first with no advance
charges**: you see it working, payment after handover.

---

**Jawad Ul Bahar** · Karachi, Pakistan ·
[GitHub](https://github.com/Jawad-Ul-Bahar) ·
[LinkedIn](https://www.linkedin.com/in/jawadulbahar)

*Just tell me what kind of website or software you have in mind — I'm here for you.*
