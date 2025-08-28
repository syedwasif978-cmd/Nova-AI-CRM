<div align="center">

# 🚀 NovaCRM — Autonomous Revenue OS

<img src="https://img.shields.io/badge/NovaCRM-v1.0.0-6366f1?style=for-the-badge&logo=openai&logoColor=white" alt="NovaCRM" />

[![CI/CD](https://github.com/nadir-sheikh09/NovaCRM/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/nadir-sheikh09/NovaCRM/actions/workflows/ci-cd.yml)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111+-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Orchestrated-black?style=flat)](https://github.com/langchain-ai/langgraph)
[![Docker Ready](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat&logo=docker&logoColor=white)](Dockerfile)
[![Redis Cached](https://img.shields.io/badge/Redis-7--Day_Cache-DC382D?style=flat&logo=redis&logoColor=white)](integrations/cache.py)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Stop chasing leads. Start closing them.**

*NovaCRM is a production-grade, multi-agent AI system that autonomously executes the entire B2B sales funnel — from raw signal to personalized outreach — using a LangGraph + CrewAI orchestration engine.*

[Quick Start](#-quick-start) · [Architecture](#-architecture) · [API Reference](#-api-reference) · [Roadmap](#-roadmap) · [Contributing](#-contributing)

</div>

---

## 📌 The Problem

Modern revenue teams juggle **5–10 siloed tools**: a CRM, an enrichment tool, an email sequencer, a forecasting dashboard, and more. Context gets lost across handoffs. SDRs spend 60% of their time on manual data entry instead of selling.

**NovaCRM collapses this entire stack into a single autonomous agent crew** that works 24/7, never loses context, and delivers a unified, actionable intelligence profile on every lead.

---

## ✨ Core Capabilities

| Capability | What It Does |
| :--- | :--- |
| 🕵️ **Deep Lead Enrichment** | Fetches verified emails, LinkedIn profiles, and company firmographics via Apollo.io, then layers LLM analysis on top |
| 📬 **Hyper-Personalized Outreach** | Generates contextual cold emails with dynamic personalization hooks based on the lead's recent activity and ICP profile |
| 📅 **Follow-Up Sequencing** | Auto-generates multi-touch outreach calendars with delay logic and tone adaptation per channel |
| 📊 **Deal Analysis & Forecasting** | Scores active deals using MEDDIC/BANT frameworks and predicts close probability |
| 📈 **Pipeline Reporting** | Synthesizes deal analysis into executive-ready pipeline health summaries |
| ⚔️ **Competitor Intelligence** | Builds real-time battle cards with objection-handling scripts against named competitors |

---

## 🧠 Architecture

NovaCRM is built on a **Supervisor-Worker orchestration pattern** using LangGraph StateGraph. A central Orchestrator classifies intent with guaranteed structured output (Pydantic), then routes deterministically to specialist agents.

```
┌─────────────────────────────────────────────────────────────────┐
│                         FastAPI Layer                           │
│          (Auth · Rate Limiting · Request Validation)           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                   ┌────────▼────────┐
                   │  SalesOrchestrator  │  ← LLM with structured output
                   │  (LangGraph Node)   │    guarantees valid JSON routing
                   └────────┬────────┘
          ┌─────────────────┼─────────────────┐
          │                 │                 │
   ┌──────▼──────┐  ┌───────▼──────┐  ┌──────▼──────┐
   │LeadEnricher │  │DealAnalyzer  │  │CompetitorInt│
   │  (CrewAI)   │  │  (CrewAI)    │  │  (CrewAI)   │
   └──────┬──────┘  └───────┬──────┘  └──────┬──────┘
          │                 │                 │
   ┌──────▼──────┐  ┌───────▼──────┐         │
   │EmailPersonal│  │PipelineReport│         END
   │  (CrewAI)   │  │  (LLM)       │
   └──────┬──────┘  └──────────────┘
          │
   ┌──────▼──────┐
   │FollowUpSched│
   │  (LLM)      │
   └─────────────┘
```

---

## 🚀 Built for Enterprise Hyperscale

### APM Telemetry & Instrumentation
NovaCRM natively supports an advanced observability matrix. Integrated into the core `FastAPI` instance is a deterministic distributed tracing layer. Every request bounds an `X-Trace-Id` generating deep `Structlog` breadcrumbs and tracking complete end-to-end traversal latency via `X-Process-Time`.

### Agent State Persistence
Using robust SQLite-backed checkpointing, multi-week B2B sales cycles seamlessly survive redeployments. Checkpointing natively enables **Human-in-the-Loop** overrides securely before state continuation. 

### PII Data Redaction
Regex-powered auto-masking intrinsically strips personal identifiable information across transit events preventing logs leaking sensitive contact information.

## ⚡ Quick Start

### Option 1: Docker (Recommended)

```bash
# 1. Clone the repository
git clone https://github.com/nadir-sheikh09/NovaCRM.git
cd NovaCRM

# 2. Configure your environment
cp .env.example .env
# Add your OPENAI_API_KEY to .env

# 3. Launch the full stack (API + Redis)
docker-compose up -d

# 4. Verify it's running
curl http://localhost:8000/health
```

**API playground:** `http://localhost:8000/docs`

---

## 📄 License & Compliance

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

---

<div align="center">
  <sub>Built with ❤️ · Powered by LangGraph, CrewAI, and OpenAI</sub><br/>
  <sub><em>Forging the next generation of RevOps Intelligence.</em></sub>
</div>
