# LeadAI — Agentic GTM Intelligence Platform

LeadAI automates SDR sales research using a seven-agent LangGraph pipeline, dynamic research tools, and a live pipeline interface.

## Core capabilities

- Five parallel enrichment agents within a seven-agent pipeline research identity, financials, market conditions, and company values through external APIs.
- A ReAct-based agent loop selects tools dynamically and routes API requests according to company context.
- Non-qualifying leads are disqualified early to avoid unnecessary downstream processing.
- A React and TypeScript frontend streams a live agent pipeline graph through Server-Sent Events.
- FastAPI coordinates the backend, APScheduler supports daily automation, and PostgreSQL persists the queue.

## Architecture

```mermaid
flowchart TB
    ui[React + TypeScript<br/>Live pipeline graph] --> api[FastAPI]
    api --> graph[LangGraph: 7-agent pipeline]
    graph --> enrich[5 parallel enrichment agents]
    enrich --> research[Identity / financials / markets / company values]
    graph --> react[ReAct research loop]
    react <-->|Dynamic tool selection and company-aware routing| external[External APIs]
    research --> external
    api -->|SSE progress| ui
    scheduler[APScheduler: daily automation] --> api
    api <--> queue[(PostgreSQL queue)]
```

Arrows show logical responsibilities rather than prescribing an undocumented qualification or per-agent execution order.

## Reported performance

| Workflow | Reported timing |
| --- | --- |
| Manual SDR research baseline | Approximately 45 minutes per lead |
| Automated research | Under 90 seconds |
| Non-qualifying lead disqualification | Under 15 seconds |

These are reported project results, not guaranteed runtimes or a reproduced controlled benchmark. External API latency, available evidence, and model responses affect individual runs. The project does not establish commercial adoption, an employer relationship with EliseAI, or improved sales conversion.

## Technology stack

LangGraph, FastAPI, Python, PostgreSQL, React, TypeScript, Server-Sent Events, APScheduler, and the Anthropic API. Research behavior is described independently of a particular model version.

## Repository layout

- `backend/agents/`: research workflow components.
- `backend/api/`: FastAPI routes.
- `backend/db/`: persistence.
- `backend/scheduler/`: scheduling.
- `backend/services/`: external API and workflow services.
- `frontend/`: application interface.
- `docker/`: local container configuration.

## Local Setup

### Backend

```bash
cd backend
python3 -m venv ../leadOSenv
source ../leadOSenv/bin/activate
pip install -r requirements.txt
```

Create `backend/.env` from `.env.example` and fill in the required API keys and database URL.

Run the backend:

```bash
cd backend
../leadOSenv/bin/uvicorn main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend expects the backend API to be running locally.

## Verification

Backend tests:

```bash
cd backend
../leadOSenv/bin/pytest tests -q
```

Frontend build:

```bash
npm --prefix frontend run build
```

## Scope

This README describes the current project summary. It does not claim a particular API count, fixed scoring formula, free-tier operating cost, production scale, or automatically delivered outreach. Local setup and verification commands are provided for development; no live API calls or performance tests were run as part of this documentation update.
