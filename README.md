# MihiMura

> **AI that helps farmers grow smarter.**
> *Weather that talks to you, a crop doctor in your pocket, and a fairer path to market — in Sinhala, Tamil and English, by text or by voice.*

**2nd Runner-Up · InnoJet · ICSBE 2026 · Kandy, Sri Lanka**

[![Demo video](https://img.shields.io/badge/Demo_Video-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white&labelColor=555555)](https://youtu.be/EYxdE1-QS1I?si=qGs3jjW_pBK0wXbO)
[![Sinhala · Tamil · English](https://img.shields.io/badge/Languages-Sinhala_%C2%B7_Tamil_%C2%B7_English-00897B?style=for-the-badge&labelColor=555555)](#at-a-glance)
[![Voice + text](https://img.shields.io/badge/Interface-Voice_%2B_Text-1A73E8?style=for-the-badge&labelColor=555555)](#at-a-glance)
[![FastAPI](https://img.shields.io/badge/FastAPI-Agents_%2B_Evidence-009688?style=for-the-badge&logo=fastapi&logoColor=white&labelColor=555555)](docs/DEVELOPMENT.md)
[![React 19 and Vite](https://img.shields.io/badge/React_19-Vite_%2B_TypeScript-149ECA?style=for-the-badge&logo=react&logoColor=white&labelColor=555555)](mihimura-web/package.json)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white&labelColor=555555)](mihimura-backend/requirements.txt)
[![Offline regressions](https://img.shields.io/badge/Offline_Tests-21_Scripts-2EA44F?style=for-the-badge&logo=pytest&logoColor=white&labelColor=555555)](#tests)
[![InnoJet ICSBE 2026](https://img.shields.io/badge/InnoJet-2nd_Runner--Up_%C2%B7_ICSBE_2026-D4A72C?style=for-the-badge&labelColor=555555)](#why-it-matters)

**[Watch the demo](https://youtu.be/EYxdE1-QS1I?si=qGs3jjW_pBK0wXbO)** · [Run locally](#run-locally) · [How it works](#how-it-works) · [Development guide](docs/DEVELOPMENT.md)

---

**For the Sri Lankan farmer who cannot wait three days for an extension visit, and for the officer who already covers thousands of fields.** MihiMura turns weather, crop photos, trusted agronomy sources and market context into **clear, safety-checked next steps** — grounded in the farm’s own situation, not a generic chat reply.

When Cyclone Ditwah hit in late 2025, whole seasons of income disappeared overnight. Agriculture still employs more than a quarter of Sri Lanka’s workforce, yet fruit and vegetable post-harvest losses remain high, and one extension officer can be responsible for thousands of farmers. MihiMura was built so help arrives in the language of the field, before the loss is irreversible.

## Watch MihiMura

[![Watch the MihiMura demo on YouTube](docs/assets/mihimura-demo-thumbnail.jpg)](https://youtu.be/EYxdE1-QS1I?si=qGs3jjW_pBK0wXbO)

**[Watch the demo →](https://youtu.be/EYxdE1-QS1I?si=qGs3jjW_pBK0wXbO)**

See the farmer journey: weather that answers in plain language, crop diagnosis from a phone photo, and market-aware guidance — in Sinhala, Tamil and English, with voice.

## At a glance

- **Three jobs, one loop.** Weather & irrigation decisions, crop health from photos, and market / planning context — routed by intent, not by hoping one prompt does everything.
- **Sinhala · Tamil · English · Voice.** Chat and reports in the farmer’s language; browser speech and optional Gemini Live / TTS for hands-busy moments in the field.
- **Evidence before advice.** Specialists pull live forecast data, climate baselines, RAG excerpts from approved sources, economics and resource plans. Claims that the evidence cannot support are softened or blocked.
- **Safety is code, not a vibe.** Hazardous requests are flagged before the model answers; application rates without approved evidence are stripped; low-confidence vision and unsafe cases escalate to an expert workflow.
- **Farm digital twin.** Farms, projects, crop stage and location stay in context so “Can I water tomorrow?” is answered for *this* field, not a textbook average.
- **Provider-flexible reasoning.** Structured generation can use Gemini, with optional xAI and Meta slots; deterministic fallbacks keep the workflow usable when a model is down.
- **Built for Sri Lanka.** Province-aware situation views, Maha / Yala season awareness in planning, and knowledge paths aimed at local crops and institutions.

### Where AI is used, and where it is not

| Part | How it works |
|---|---|
| Intent router, mode guard, tool planner | **Deterministic.** Keyword / phrase routing in Sinhala, Tamil and English — no model call to pick the workflow |
| Intervention & safety, evidence validation | **Deterministic rules.** Warnings, confirmation flags, rate removal, claim checks |
| Weather, climate baseline, economics, resources, market registry | **Tools / data.** Open-Meteo, NASA POWER, planning tables, static channel registry — models explain, they do not invent the numbers |
| Simple Chat, Decision Support, Full Report | **Language models** (Gemini fast / reasoning tiers; optional xAI then Meta) write from loaded context and tool evidence |
| Crop Vision | **Vision model** on 1–4 photos with confidence gates; demo path is labelled when no model is available |
| Voice | Browser STT → same `/ask-ai` path; optional Gemini Live token and Gemini TTS; browser speech fallback |

MihiMura is designed so **unsafe or thin evidence fails closed**: ask for more information, mark uncertainty, or escalate — never invent a chemical dose.

## Why it matters

| Pressure on Sri Lankan farming | What farmers do today | What MihiMura does |
|---|---|---|
| Extreme weather and floods | Wait for radio / neighbour advice; irrigate by habit | Ask in plain language; 14-day risk horizon and crop-aware decision support |
| Crop disease spotted too late | Walk to an officer or spray by guess | Photo → cautious differential diagnosis → safe next steps or expert escalation |
| Unfair price discovery | Accept the middleman’s number | Market channels, quotation checklist and planning economics beside the advice |
| Language and literacy barriers | English-only apps, typing-heavy UIs | Sinhala / Tamil / English + voice |
| One officer, thousands of farmers | Help arrives after the loss | Triage routine questions; escalate only what needs a human |

**Goal:** less crop loss, less chemical overuse, and fairer income for the people who feed the nation — from guesswork to grounded harvests.

## Who it's for

| Who | What they do | What they get |
|---|---|---|
| **Smallholder farmers** | Ask weather / irrigation questions, photograph sick plants, plan a season | Clear actions in their language, with sources and safety checks |
| **Extension officers & agronomists** | Review escalated cases | Photos, model outputs and farm context in an expert-case workflow |
| **Coops, buyers, programmes** | Follow regional situation | Province crop-condition views and a path toward fairer market visibility |
| **Builders & judges** | Run the stack locally | Offline regression suite, documented provider setup, demo auth path |

## See the product surfaces

| Surface | What it shows |
|---|---|
| **Welcome** | National crop-condition map across nine provinces; live vs baseline situation |
| **Dashboard / Overview** | Farm twin, alerts and next actions |
| **AI workspace** | Chat, decision support and full-report modes with answer traces |
| **Scan (Crop Doctor)** | Multi-photo diagnosis with confidence and escalation |
| **Farms · Projects · Tasks** | Persistent field context the agents actually use |
| **Disaster / intelligence map** | Weather-linked risk views |
| **Reports** | Multilingual PDF planning reports |
| **Suppliers / commerce** | Market-facing listings and channels (evolving) |
| **Admin / expert cases** | Review queue for escalations |

## How it works

```
 Farmer (si / ta / en · text or voice)
        │
        ▼
 Context loader  →  Intent Router  →  Mode Guard
        │                 │
        │     ┌───────────┼──────────────────────┐
        │     ▼           ▼                      ▼
        │  Simple Chat  Decision Support    Full Report
        │     │           │                      │
        │     │     Tool Planner → specialists   │
        │     │     (weather · climate · RAG ·   │
        │     │      market · economics ·        │
        │     │      resources · soil/water)     │
        │     │           │                      │
        │     └──── Safety → Model → Validate ───┘
        │                       │
        ▼                       ▼
   Crop Vision (/diagnose-image)     Expert escalation when confidence
   + Intervention & Safety           or safety rules require a human
```

### Agents and specialists (implemented)

| Component | Role |
|---|---|
| **Orchestrator** | Builds the turn, picks the workflow, records routing and latency |
| **Intent Router + Mode Guard** | Rules-based mode / intent in three languages; refuses silent mismatch |
| **Simple Chat** | Explanations and app help with knowledge search |
| **Decision Support** | Tool plan → evidence → safety → model → claim validation |
| **Full Report** | Clarifies missing facts, then multilingual PDF pipeline |
| **Crop Vision** | Cautious photo diagnosis with confidence gates |
| **Intervention & Safety** | Pre- and post-model guardrails; strips unsupported rates |
| **Evidence validation** | Scores evidence quality; softens unsupported claims |
| **Voice layer** | Same grounded answer path as typed chat |

Optional provider order for structured text: **xAI → Meta → Gemini** (only when keys and model IDs are configured). Image paths require an explicitly configured vision model.

## Run locally

Use **Python 3.11**, **Node.js 22+**, and Noto Sans Sinhala / Tamil fonts if you generate multilingual PDFs. Full verification steps live in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

### Backend

```powershell
cd mihimura-backend
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
if (!(Test-Path .env)) { Copy-Item .env.example .env }
.\.venv\Scripts\python.exe -m uvicorn app.main:app --port 8000
```

### Frontend

```powershell
cd mihimura-web
npm ci
if (!(Test-Path .env)) { Copy-Item .env.example .env }
npm run dev
```

Vite proxies `/api` to port 8000. Open the URL printed by Vite (typically `http://localhost:5173`).

### Configure providers (optional for offline UI)

Secrets stay server-side in `mihimura-backend/.env` (never commit them):

| Setting | Purpose |
|---|---|
| `GEMINI_*` / model IDs | Default Gemini chat, vision, embeddings, Live, TTS |
| `XAI_API_KEY`, `XAI_MODEL` | Optional first structured-text provider |
| `META_API_KEY`, `META_MODEL` | Optional second provider |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Auth, profiles, knowledge RPC, storage |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` | Browser auth only |
| `DEMO_MODE` + `VITE_DEMO_AUTH` | Isolated demo only — keep false in production |

Without live keys, many agent paths still exercise deterministic routing, safety and labelled fallbacks. Live weather, embeddings and model answers need the corresponding credentials and network egress.

## Tests

CI runs compile + offline backend scripts and frontend lint/build (see `.github/workflows/ci.yml`). From `mihimura-backend`:

```powershell
.\.venv\Scripts\python.exe -m compileall -q app
Get-ChildItem tests\*_test.py | Where-Object { $_.Name -ne 'smoke_test.py' } | ForEach-Object {
  Write-Host $_.Name
  .\.venv\Scripts\python.exe $_.FullName
}
```

`smoke_test.py` needs a disposable configured Supabase project — run it manually, never against production data.

Frontend:

```powershell
cd mihimura-web
npm run lint
npm run build
```

## Folder structure

```
mihimura-backend/     FastAPI app: agents, API, services, knowledge, tests
mihimura-web/         React 19 + Vite PWA (dashboard, AI, farms, maps, reports)
docs/                 DEVELOPMENT.md, rebuild plan, README assets
docs/assets/          Demo poster / YouTube thumbnail
documents/            Research and survey PDFs used for domain context
demo-video/           Local demo recordings
scripts/              Dev helpers (e.g. start-dev.ps1)
.github/workflows/    CI for backend regressions and frontend build
```

## Honest limits

- **Decision support, not a licensed agronomist.** Low-confidence and hazardous cases should escalate to a human officer.
- **Knowledge coverage is curated and incomplete.** Prefer cited excerpts; keyword fallbacks are labelled as weak evidence.
- **Market prices are not a live national feed yet.** Channel / checklist intelligence is present; HARTI/CBSL-style live pricing is roadmap.
- **Weather is a point forecast path today.** Ensemble bias-correction and official DoM warning override are designed but not fully shipped.
- **Crop vision has no per-crop CNN in-repo yet.** Gemini vision + confidence gates; local field datasets are the path to stronger models.
- **Demo mode is for disposable deployments only.** Shared demo identity can modify its own records.
- **No real farmer PII in demos.** Use synthetic farms and consented test data for live checks.

## Origin

Built for **InnoJet @ ICSBE 2026** (Kandy), where MihiMura placed **2nd Runner-Up**. Concept and field discovery were grounded in conversations with farmers across Sri Lankan growing areas; the product target remains practical: fewer lost seasons, safer interventions, fairer income.

**Explore:** [Demo on YouTube](https://youtu.be/EYxdE1-QS1I?si=qGs3jjW_pBK0wXbO) · [Development & verification](docs/DEVELOPMENT.md) · [Reliability plan](docs/MIHIMURA_REBUILD_PLAN.md)

---

*MihiMura is an engineering research and demonstration platform. It does not replace official meteorological warnings, registered pesticide labels, or professional agricultural advice.*
