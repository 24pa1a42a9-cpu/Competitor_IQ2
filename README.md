# CompetitorIQ — Enterprise Competitive Intelligence Platform

CompetitorIQ is a production-grade, evidence-grounded Competitive Intelligence System that ingests public competitor signals, detects multi-event patterns, synthesizes strategic analyses, generates executive reports, and powers AI-driven intelligence queries backed by **PostgreSQL** ground truth, local **Ollama LLM (`qwen2.5:3b`)** grounded reasoning, and optional **Hindsight Cloud** vector memory.

---

## System Architecture

```text
PUBLIC SOURCE (News, Releases, Pricing, Careers)
       │
       ▼
SCHEDULER (Per-Source Polling, Lock Concurrency, Backoff)
       │
       ▼
SOURCE ADAPTER (NewsPress, ProductRelease, PricingPage, CareersHiring)
       │
       ▼
FETCH & PARSE (SSRF Domain Allowlisting, Rate Limits, Paywall Protection)
       │
       ▼
INGESTION PIPELINE (SHA-256 Content Deduplication & Normalization)
       │
       ▼
DATABASE PERSISTENCE (PostgreSQL + Prisma Ground Truth Schema)
       │
       ▼
ALERT ENGINE (Deterministic Rule Matching & Threat Evaluation)
       │
       ▼
HINDSIGHT MEMORY (RETAIN ➔ RECALL ➔ REFLECT with Safe Fallback)
       │
       ▼
OLLAMA LOCAL LLM ENGINE (qwen2.5:3b Grounded Reasoning & Brief Synthesis)
       │
       ▼
INTELLIGENCE ENGINES
 ├── CONNECT THE DOTS (Cross-Event Multi-Node Pattern Analysis)
 ├── STRATEGIC ANALYSIS (FACT / OBSERVATION / INFERENCE / IMPLICATION / UNKNOWN)
 ├── COMPETITIVE COMPARISON (Multi-Competitor Evidence Matrix)
 └── EXECUTIVE REPORTS (C-Level Intelligence Synthesis)
       │
       ▼
COMPETITOR IQ AGENT & REACT FRONTEND WORKSPACE
```

---

## Core Capabilities

* **Continuous Signal Ingestion:** Automated polling scheduler with concurrency locks, exponential backoff, SSRF domain allowlisting, and SHA-256 content deduplication.
* **Structured Epistemic Reasoning:** Separates every strategic analysis into verifiable **Fact**, **Observation**, **Inference**, **Implication**, and **Unknown** tiers backed by database citations.
* **Cross-Event Pattern Detection:** Connects isolated pricing changes, hiring shifts, and product releases across timelines to surface emerging competitor strategies.
* **Multi-Tier Graceful Degradation:**
  1. **Full Stack:** Hindsight Cloud semantic memory (`RETAIN → RECALL → REFLECT`) + local Ollama (`qwen2.5:3b`) synthesis.
  2. **Memory Degraded:** If Hindsight credits are exhausted (`UNAVAILABLE_INSUFFICIENT_CREDITS`), reports truthful `DEGRADED` status while continuing local Ollama reasoning over PostgreSQL ground truth.
  3. **LLM Offline Fallback:** If Ollama is stopped or unreachable, automatically falls back to deterministic rule-based brief synthesis with zero application crashes.

---

## Ollama Local LLM Integration (`qwen2.5:3b`)

CompetitorIQ uses local Ollama with `qwen2.5:3b` for grounded AI reasoning and brief synthesis.

### 1. Environment Setup
Ensure Ollama is installed and running locally:
* **Base URL:** `http://localhost:11434`
* **Chat API:** `http://localhost:11434/api/chat`
* **Configured Model:** `qwen2.5:3b`

```bash
# Pull model if not already downloaded
ollama pull qwen2.5:3b

# Verify interactive model execution
ollama run qwen2.5:3b
```

### 2. Health & Readiness Endpoints
* `GET /api/health/ready` — System readiness across PostgreSQL, Hindsight, and Ollama.
* `GET /api/health/ollama` — Dedicated Ollama connectivity and model availability check:

```json
{
  "success": true,
  "data": {
    "status": "ok",
    "reachable": true,
    "model": "qwen2.5:3b",
    "baseUrl": "http://localhost:11434",
    "modelAvailable": true,
    "message": "Ollama reachable and model 'qwen2.5:3b' is ready."
  }
}
```

---

## Environment Configuration

Create a `.env` file in the project root:

```env
# Server Port & Node Environment
PORT=5000
NODE_ENV=production
FRONTEND_URL=http://localhost:5173

# Ollama Local LLM Configuration
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen2.5:3b
OLLAMA_TIMEOUT_MS=15000

# PostgreSQL Database Connection
DATABASE_URL="postgresql://user:password@localhost:5432/competitor_iq?schema=public"

# Continuous Monitoring Scheduler
MONITORING_ENABLED=true

# Server-Side Hindsight Cloud Memory Configuration
HINDSIGHT_API_KEY="your-hindsight-api-key"
HINDSIGHT_API_URL="[https://api.hindsight.vectorize.io](https://api.hindsight.vectorize.io)"
HINDSIGHT_BANK_ID="competitorIQ"

# CORS Allowed Origins (Comma-separated)
ALLOWED_ORIGINS="http://localhost:5173,http://localhost:3000"
```

> **Security Note:** All Ollama and Hindsight API calls execute strictly on the backend server; no API keys or private configurations are exposed to the client.

---

## Getting Started

### 1. Database Setup
```bash
# Apply Prisma migrations and generate client
npx prisma migrate dev
npx prisma generate
```

### 2. Run Application
```bash
# Start backend server (http://localhost:5000)
npm run server

# Start frontend workspace (http://localhost:5173)
npm run dev

# Build production bundle
npm run build
```

---

## Testing & Quality Verification

```bash
# Run full unit, integration, and E2E pipeline test suite (112 tests across 31 suites)
npm test

# Run code linter
npm run lint
```

---

## License

MIT
