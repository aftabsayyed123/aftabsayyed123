# Hi, I'm Aftab Sayyed 👋

### AI Automation Engineer · Python · LangGraph · RAG · n8n · FastAPI · Docker

I build AI agents and workflow automations that take repetitive work off support, sales and operations teams, with a human kept in the loop wherever a mistake would cost money. I have 7+ years of customer support and operations experience (VOIS / Vodafone, Tech Mahindra, Concentrix), so I design automations around how support teams actually work.

**Open to:** remote AI automation roles and freelance projects · 📍 Pune, India (IST, flexible overlap with EU/US)

[![Live demo](https://img.shields.io/badge/Live%20demo-SupportPilot-2b5b84?style=for-the-badge)](https://54-206-181-199.sslip.io/demo/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/aftab-sayyed-18b818214/)
[![Email](https://img.shields.io/badge/Email-Contact-555?style=for-the-badge&logo=gmail)](mailto:aftabsayyed78612345@gmail.com)

---

## What I can build for you

| You need | I deliver |
| --- | --- |
| Fewer repetitive support tickets | An AI support agent that answers from your help docs (RAG), looks up orders securely and hands risky cases to a person |
| Faster lead follow-up | Lead capture → AI scoring → CRM (Zoho, Salesforce, HubSpot) → personalised email with human approval |
| Bookings and payments without manual work | Chat booking agents connected to Bókun, Stripe and Google Sheets, with driver or staff dispatch |
| Automations you can trust in production | Error alerts, logging, retries, tests, Docker and HTTPS deployment |

---

## ⭐ Featured: SupportPilot (live, deployed)

**AI customer support agent in Python, deployed to the cloud with Docker and HTTPS.**
[**▶ Try the live demo**](https://54-206-181-199.sslip.io/demo/) · [Code](https://github.com/aftabsayyed123/supportpilot)

![SupportPilot live demo](assets/supportpilot-demo.png)

```mermaid
flowchart LR
    C[Customer chat] -->|POST /chat| API[FastAPI]
    API --> G[LangGraph agent]
    G --> O[Order lookup tool<br/>email-verified]
    G --> R[RAG answer<br/>Qdrant + OpenAI]
    G --> H{Risky?}
    H -->|yes| P[Pause: human approves,<br/>edits or rejects]
    P --> T[Ticket]
    T --> N[n8n webhook] --> S[Google Sheets]
```

- **LangGraph agent** plans each message: order lookup, policy answer, both, or escalation to a human
- **RAG with sources** over help-centre docs in Qdrant, with a confidence threshold and safe handoff
- **Human-in-the-loop:** damaged items, wrong items and legal threats pause for a reviewer before any reply is sent
- **Production setup:** Docker Compose, Caddy HTTPS, GitHub Actions CI, structured logging, AI cost tracking, rate limits and backups
- **Quality:** 42 automated tests plus a 21-case RAG evaluation set, including prompt-injection checks

`Python` `OpenAI` `LangGraph` `FastAPI` `Pydantic` `Qdrant` `n8n` `Docker` `Caddy` `GitHub Actions` `pytest`

---

## More projects

### Hidden Gems Travel: AI booking, payment and driver dispatch
A multilingual (EN/IT/ES/FR/PT) chat agent for a tour company that books tours, takes Stripe payments, signs Bókun API requests (HMAC) and dispatches drivers with Accept/Decline buttons. On-site cash goes into a Google Sheets ledger, and an error handler emails the cause and fix steps.

```mermaid
flowchart LR
    A[Customer chat<br/>5 languages] --> B[AI agent + tour data]
    B --> C[Python: validate + price]
    C --> D[Bókun booking<br/>HMAC signed]
    D --> E[Stripe Checkout]
    E -->|paid webhook| F[Driver dispatch<br/>Accept / Decline]
    F --> G[Cash ledger<br/>Google Sheets]
```
[Code](https://github.com/aftabsayyed123/hidden-gems-travel) · [99-second walkthrough](https://github.com/aftabsayyed123/hidden-gems-travel/blob/main/docs/video/hidden-gems-travel-walkthrough.mp4) · `n8n` `Python` `Stripe` `Bókun API` `Google Sheets` `Telegram`

### LeadFlow AI 2.0: lead qualification and CRM automation
Validates incoming leads, removes duplicates, scores them with AI, creates them in Zoho CRM and drafts a personalised sales email that a person approves before it is sent.

```mermaid
flowchart LR
    A[Lead webhook] --> B[Validate + dedupe]
    B --> C[AI analysis + score]
    C --> D[Zoho CRM]
    D --> E[AI sales email draft]
    E --> F{Human approves?}
    F -->|yes| G[Gmail send]
```
[Code](https://github.com/aftabsayyed123/leadflow-ai-automation) · [Video demo](https://youtu.be/WjzOJd96DA8) · `n8n` `OpenAI` `Zoho CRM` `Gmail` `Webhooks`

### SupportPilot (n8n edition)
The no-code first version of SupportPilot: RAG over support docs with Qdrant and Gemini, intent and priority routing, and handoff tickets in Google Sheets with email alerts.
[Code](https://github.com/aftabsayyed123/supportpilot-ai-customer-support) · `n8n` `Qdrant` `Gemini` `Google Sheets` `Gmail`

---

## Skills

| Area | Tools |
| --- | --- |
| AI and agents | OpenAI API, Google Gemini, LangGraph, tool calling, prompt engineering, multilingual agents |
| RAG | Qdrant, embeddings, retrieval evaluation, source citation |
| Automation | n8n (webhooks, sub-workflows, error workflows, schedules), Make |
| Backend | Python, FastAPI, Pydantic, REST APIs, webhooks, SQL |
| Integrations | Zoho CRM, Salesforce, HubSpot, Stripe, Bókun, Google Sheets, Gmail, Telegram |
| Deployment | Docker, Docker Compose, Caddy (HTTPS), GitHub Actions CI, logging, monitoring |
| Ways of working | Cross-functional work with support, sales and operations teams; documentation; testing |

---

*All projects use fictional data and demo or test modes. None are connected to any employer's systems.*
