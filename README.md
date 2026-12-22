# Hi, I'm Aftab Sayyed 👋

### AI Automation Engineer · LLM agents · RAG · LLM evaluation · Python · FastAPI · LangGraph · n8n

I build AI agents and automations for support, sales and operations teams, and I build them the way production systems
need to be built: **the AI extracts and drafts, plain code makes the decisions, and a person approves anything that
costs money or touches customers.** Every project below is tested, containerised, and evaluated on real model runs.

I have 7+ years of customer support and operations experience (VOIS / Vodafone, Tech Mahindra, Concentrix), so I design
automations around how support and ops teams actually work.

**Open to:** remote AI engineer / AI automation roles and freelance projects · 📍 Pune, India (IST, overlap with EU/US)

[![Live demo](https://img.shields.io/badge/Live%20demo-SupportPilot-2b5b84?style=for-the-badge)](https://54-206-181-199.sslip.io/demo/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/aftab-sayyed-18b818214/)
[![Email](https://img.shields.io/badge/Email-Contact-555?style=for-the-badge&logo=gmail)](mailto:aftabsayyed78612345@gmail.com)

---

## What I can build for you

| You need | I deliver | Proof below |
| --- | --- | --- |
| Faster, smarter lead follow-up | Lead scoring with reasons, company research, AI-drafted replies a person approves, CRM + email automation | LeadFlow |
| Support agents who answer faster without mistakes | Agent-assist: ticket understanding, policy-based next steps, grounded draft replies, PII masking, approval rules | Support Copilot, SupportPilot |
| Confidence that your AI app is good *and stays* good | Evaluation datasets, calibrated LLM judges, CI quality gates, live quality/cost dashboards and alerts | LLM Eval Platform |
| Operations agents you can trust | Agents with read-only tools, code that validates every claim, Slack approval, Jira tickets, postmortems | NetOps Incident Agent |

---

## ⭐ Main projects

### 1 · LeadFlow — AI lead qualification with human approval
[**▶ Watch the demo (2:51)**](https://github.com/aftabsayyed123/leadflow/blob/main/docs/video/leadflow_demo.mp4) · [Code](https://github.com/aftabsayyed123/leadflow) · `Python` `LangGraph` `FastAPI` `OpenAI` `n8n` `Zoho CRM` `Gmail` `Docker`

![LeadFlow: approve the AI draft, sent to n8n → Zoho CRM + Gmail](assets/leadflow-approval.jpg)

- **LangGraph pipeline:** prompt-injection guard → fact extraction + company research in parallel → **deterministic scoring with reasons** → AI draft → **pause for human approval** → CRM
- **End to end:** approved leads go through an **n8n** webhook into **Zoho CRM** and a **Gmail** reply; warm leads go to nurture with no email
- **Checked on real messy leads** (Hinglish, "1.2 crore", prompt injections) with a fact-level eval, not just tier accuracy · **71 tests** · Docker · CI

### 2 · Enterprise Customer Service Copilot — agent-assist for support teams
[**▶ Watch the demo (1:24)**](https://github.com/aftabsayyed123/cs-copilot/blob/main/docs/video/copilot_demo.mp4) · [Code](https://github.com/aftabsayyed123/cs-copilot) · `FastAPI` `PostgreSQL` `Redis` `OpenAI` `JWT` `SSE` `Docker`

![Copilot: insight, next best actions and a grounded draft](assets/copilot-agent-assist.jpg)

- Reads each ticket (intent, sentiment incl. sarcasm, urgency, Hinglish), **masks PII before any AI call**, and **business rules — not the model — decide the next actions** (e.g. refunds over a limit need a supervisor)
- Draft replies stream live, grounded in help articles; agents can't send what their role doesn't allow
- Multi-tenant, JWT roles, audit log, Redis job queue with retries and dead-letter list · **real-model check 10/10 at $0.0024** · **51 tests** on SQLite and Postgres

### 3 · LLM Evaluation & Monitoring Platform — measure before release, watch after
[**▶ Watch the demo (2:34)**](https://github.com/aftabsayyed123/llm-eval-platform/blob/main/docs/video/evalkit_demo.mp4) · [Code](https://github.com/aftabsayyed123/llm-eval-platform) · `Python` `FastAPI` `Prometheus` `Grafana` `PostgreSQL` `GitHub Actions`

![A bad release blocked by the quality gate](assets/evalkit-quality-gate.jpg)

- Versioned datasets, claim-level groundedness, an **LLM judge calibrated against human labels (Cohen's κ)** and **paired-bootstrap confidence intervals**, so noise isn't mistaken for a regression
- **CI quality gate** fails a pull request when quality drops significantly; a live SDK scores production traffic into **Prometheus + Grafana** with alerts
- Connected to SupportPilot: the first real run found **two bugs in my own evaluator** (fixed and covered by tests) before trusting its verdict

### 4 · Agentic Network Incident Assistant — an on-call AI with guardrails
[**▶ Watch the demo (1:46)**](https://github.com/aftabsayyed123/netops-incident-agent/blob/main/docs/video/netops_demo.mp4) · [Code](https://github.com/aftabsayyed123/netops-incident-agent) · `Python` `scikit-learn` `LangGraph` `OpenAI` `Slack API` `Jira API` `MCP`

![Slack approval: the agent's fix runs only after a human approves](assets/netops-slack-approval.jpg)

- **Isolation Forest** detection + topology correlation turns 7 alarms into one P1 with a root-cause suspect
- The agent investigates with **read-only tools only**; **code validates every citation and drops actions outside the runbook**
- Risky fixes pause (LangGraph `interrupt`) for **Approve/Reject in Slack** (signed, replay-protected callbacks) → execution → **Jira ticket** → postmortem
- **Stage-by-stage eval on real model runs: 100% across 15 incidents**, after fixing the gaps it exposed · MCP server for Claude Desktop · **43 tests**

### ▶ SupportPilot — AI support agent, live in the cloud
[**Try the live demo**](https://54-206-181-199.sslip.io/demo/) · [Code](https://github.com/aftabsayyed123/supportpilot) · `LangGraph` `RAG` `Qdrant` `FastAPI` `Docker` `Caddy` `AWS EC2`

- Order lookup, policy answers with sources (RAG), and human review for risky cases; deployed on **AWS EC2** with Docker Compose, HTTPS, rate limits and backups · **62 tests** + a 21-case RAG eval

---

## Earlier n8n projects
- **[Hidden Gems Travel](https://github.com/aftabsayyed123/hidden-gems-travel)** — multilingual booking agent: Bókun (HMAC-signed API), Stripe Checkout, driver dispatch, cash ledger · [99-second walkthrough](https://github.com/aftabsayyed123/hidden-gems-travel/blob/main/docs/video/hidden-gems-travel-walkthrough.mp4)
- **[LeadFlow AI 2.0](https://github.com/aftabsayyed123/leadflow-ai-automation)** — the no-code first version of LeadFlow (n8n, OpenAI, Zoho CRM, Gmail) · [video](https://youtu.be/WjzOJd96DA8)
- **[SupportPilot (n8n edition)](https://github.com/aftabsayyed123/supportpilot-ai-customer-support)** — RAG with Qdrant + Gemini, routing, handoff tickets

---

## Experience

**Senior Associate · _VOIS (Vodafone Intelligent Solutions)** · Jun 2022 – Present · Remote

Technical support and operations for Vodafone customers and internal teams, working closely with IT, network operations and automation teams.

- **Automation & process improvement:** worked with internal teams on automation and self-service projects (mapped repetitive support journeys, supplied real customer scenarios and edge cases, tested chatbot and knowledge-base flows before rollout); gave front-line feedback on CRM and ticketing workflows to improve routing, handovers and agent productivity
- **Incident & technical support:** root cause analysis on complex issues across phone, chat and video; supported network incident handling with NOC and escalation teams (evidence, runbooks, clear tickets); cross-team resolution with IT and billing within SLA, including disaster-recovery troubleshooting
- **Why it matters here:** the projects above come from these workflows: the support copilot, the lead agent and the network incident agent automate the kind of work I do and see every day

**Senior Executive · Tech Mahindra** · May 2021 – May 2022

- Customer retention, complaint-data analysis for churn signals, and customer-behaviour reports for sales and retention teams

---

## Skills

| Area | What I use |
| --- | --- |
| LLM apps & agents | OpenAI API (tool calling, JSON mode, streaming), LangGraph (state, fan-out, `interrupt`, checkpoints), prompt design, MCP |
| RAG | Qdrant, embeddings, chunking, source citation, retrieval evaluation |
| Evaluation & safety | Eval datasets, LLM-as-judge calibration, bootstrap CIs, CI quality gates, prompt-injection and PII guardrails |
| Backend | Python, FastAPI, Pydantic, SQLAlchemy, PostgreSQL, SQLite, Redis, REST APIs, webhooks, JWT |
| Automation & integrations | n8n, Zoho CRM, Gmail, Slack (Block Kit, signed callbacks), Jira, Stripe, Bókun, Google Sheets |
| ML | scikit-learn (Isolation Forest anomaly detection) |
| DevOps & observability | Docker, Docker Compose, GitHub Actions, AWS EC2, Caddy/HTTPS, Prometheus, Grafana, structured logging, cost tracking |
| Testing | pytest (unit, integration, fake-model tests), offline CI with deterministic stand-ins |

---

*All projects use simulated or fictional data and demo/test modes. None are connected to any employer's systems.*
