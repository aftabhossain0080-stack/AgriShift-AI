# AgriShift AI

NASA-powered crop advisory for smallholder farmers in **Hooghly District, West Bengal** (Lower Gangetic Plains, agro-climatic zone WB-4). The system turns Earth observation data into crop recommendations, a transparent 100-point suitability score, irrigation guidance, and rotation advice.

Pilot coordinates: **22.90°N, 88.40°E**. Rules are calibrated against ICAR and Bidhan Chandra Krishi Viswavidyalaya (BCKV) packages of practice.

The repository is two decoupled apps:

| Folder | Stack | Role | Default URL |
|---|---|---|---|
| [`frontend/`](frontend/) | Next.js 14, TypeScript, Tailwind, next-intl | Bilingual (English / Bengali) web UI | [http://localhost:3000](http://localhost:3000) |
| [`backend/`](backend/) | FastAPI, Python 3.11+, Pydantic v2 | NASA ingest, cleaning, scoring API | [http://localhost:8000](http://localhost:8000) |

There is **no database**. Each request is processed in memory: farmer inputs plus live satellite data in, ranked crops out.

---

## What it does

1. **100-point suitability scoring** — temperature match (0–30), root-zone soil moisture (0–25), rainfall (0–25), crop rotation synergy (−20 to +20). Every point traces to a physical or agronomic rule, not a black-box model.
2. **Regional crops** — mustard, lentil, potato, maize, Aman paddy, boro rice, jute, wheat/sesame (see crop table below).
3. **Irrigation and risk** — stage-oriented water advice, dry-spell / heat / moisture alerts from SMAP and POWER.
4. **Rotation and residue** — penalties for monoculture and disease carryover; stubble guidance without open-field burning.
5. **Resilience** — if the API is down, the frontend can fall back to ICAR/BCKV mock data (`NEXT_PUBLIC_USE_MOCKS` or automatic timeout fallback).

---

## Architecture

```
 Farmer (browser)
        │
        │  locale routes /en, /bn
        ▼
 ┌──────────────────────────────────┐
 │  frontend/  Next.js 14           │
 │  advice wizard → results pages   │
 │  TanStack Query + typed adapters │
 └──────────────┬───────────────────┘
                │  POST /api/v1/agriculture/recommendations
                ▼
 ┌──────────────────────────────────┐
 │  backend/  FastAPI               │
 │  1. Validate farmer profile      │
 │  2. Phase 5: NASA pipeline       │
 │  3. Phase 6: ICAR/BCKV scoring   │
 └──────┬──────────┬──────────┬─────┘
        │          │          │
        ▼          ▼          ▼
   NASA POWER   NASA SMAP   NASA GPM IMERG
   (weather,    (soil       (rainfall;
    solar, RH)   moisture)   POWER fallback)
```

### Design principles

- **Decoupled client and API** — the UI never consumes raw Pydantic shapes; `frontend/src/lib/api/adapters.ts` normalizes responses.
- **Stateless API** — no farm records stored server-side; CORS is configured for the Next.js origin.
- **Data provenance** — NASA sentinel values (`-999`) become `null`, never fake zeros. Rainfall is attributed to a single source so POWER and GPM are not double-counted.
- **Explainable agronomy** — scores are deterministic rubrics, not probabilities of yield or profit.
- **Graceful NASA failure** — missing Earthdata credentials or GPM timeouts fall back to POWER precipitation and surface that status in the payload.

### Request path (recommendations)

1. Farmer completes the intake wizard (location, soil, standing crop, acreage).
2. Frontend `POST`s to `/api/v1/agriculture/recommendations` (also available unversioned at `/agriculture/recommendations`).
3. Backend validates the profile and infers the next season (for example Kharif → Rabi).
4. **Phase 5 pipeline** pulls NASA POWER (`T2M`, `RH2M`, solar, precipitation), SMAP root-zone and surface wetness, and GPM IMERG rainfall; cleans sentinels; aligns dates; computes dry days, thermal trend, water stress.
5. **Phase 6 engine** scores supported crops, applies rotation and disease penalties, caps confidence when data is missing, and returns the **top 3** crops with reasons, risks, water advice, and limits.
6. UI renders ranked cards, charts, and bilingual copy. If the API times out (~10s), mock agronomic fixtures are shown and flagged `is_mock: true`.

---

## Repository layout

```text
AgriShift-AI/
├── README.md                 # This file
├── docker-compose.yml        # Frontend :3000 + backend :8000
├── .gitignore
│
├── frontend/                 # Next.js application
│   ├── src/app/[locale]/     # Pages: home, advice, results, crops, legal
│   ├── src/components/       # Wizard, demo, results, layout, UI primitives
│   ├── src/hooks/            # TanStack Query (useRecommendations)
│   ├── src/lib/api/          # Client, schema mirrors, adapters, mocks
│   ├── src/i18n/             # next-intl routing (en, bn)
│   ├── messages/             # Translation JSON
│   ├── public/images/        # Static photos
│   ├── tests/                # Playwright
│   ├── docs/                 # API contract, merge checklist, UI handover
│   ├── Dockerfile
│   └── package.json
│
└── backend/                  # FastAPI application
    ├── app/main.py           # App, CORS, router mount
    ├── app/api/              # farmer, nasa, agriculture, recommendations
    ├── app/schemas/          # Pydantic request/response models
    ├── app/services/         # NASA clients, cleaner, integrator, engine
    ├── app/utils/config.py   # Settings from .env
    ├── tests/                # pytest
    ├── docs/                 # Architecture, API, pipeline, crop rules
    ├── Dockerfile
    └── requirements.txt
```

### Backend layers

| Layer | Path | Job |
|---|---|---|
| Routes | `backend/app/api/` | HTTP controllers |
| Contracts | `backend/app/schemas/` | Validation and OpenAPI types |
| NASA + pipeline | `backend/app/services/` | Fetch, clean, integrate, score |
| Config | `backend/app/utils/config.py` | Host, CORS, Earthdata, default lat/lon |

### Frontend surfaces

| Route | Purpose |
|---|---|
| `/en`, `/bn` | Landing: problem, method, live demo |
| `/[locale]/advice` | Four-step farmer intake wizard |
| `/[locale]/results` | Ranked crops, charts, what-if, print |
| `/[locale]/crops/[slug]` | Static agronomic crop profiles |
| `/[locale]/demo` | Standalone demo form |
| `/[locale]/privacy`, `/terms` | Legal pages (draft banners) |

---

## NASA data used

| Source | Variables (examples) | Role |
|---|---|---|
| **NASA POWER** | `T2M`, `PRECTOTCORR`, `RH2M`, `ALLSKY_SFC_SW_DWN` | Daily weather, rainfall fallback, solar for irrigation |
| **NASA SMAP** (Catchment L4 via POWER/GMAO) | `GWETTOP`, `GWETROOT`, `GWETPROF` | Surface and root-zone wetness, water stress |
| **NASA GPM IMERG** | Daily precipitation granules | Preferred rainfall when Earthdata auth is available |

GPM OPeNDAP needs `EARTHDATA_USERNAME` and `EARTHDATA_PASSWORD` in `backend/.env`. POWER and SMAP summaries can run without those credentials.

---

## Scoring (100 points)

| Factor | Range | Meaning |
|---|---|---|
| Temperature match | 0–30 | How well recent `T2M` fits the crop’s thermal window |
| Root-zone moisture | 0–25 | SMAP `GWETROOT` vs crop water need |
| Rainfall accumulation | 0–25 | Aligned precipitation vs seasonal requirement |
| Rotation synergy | −20 to +20 | Preceding crop: bonus, monoculture penalty, disease family (e.g. Solanaceae) |

Missing satellite data does not invent values. Suitability is capped (for example “conditionally suitable”) so a high score is not implied from empty series.

Scores are **not** yield forecasts or profit guarantees.

---

## Supported crops (Hooghly)

| ID | Crop | Season | Water | Irrigation | Source |
|---|---|---|---|---|---|
| `potato` | Potato | Rabi | Medium | Mandatory | ICAR-CPRI |
| `mustard` | Mustard / rapeseed | Rabi | Low | Optional | ICAR-DRMR |
| `lentil` | Lentil / masoor | Rabi | Low | Optional | ICAR-IIPR |
| `maize` | Maize | Rabi / Kharif | Medium | Often needed in Rabi | ICAR-IIMR |
| `paddy_aman` | Aman paddy | Kharif | Very high | Rainfed | ICAR-NRRI |
| `boro_rice` | Boro (summer) rice | Boro | Very high | Mandatory | ICAR-NRRI |
| `jute` | Tossa jute | Zaid | Medium–high | Optional | ICAR-CRIJAF |
| `sesame` | Sesame / til | Zaid | Low | Optional | ICAR-IIOR |

The UI crop catalog also includes wheat on the frontend knowledge pages; the live engine set is defined in `backend/app/services/crop_knowledge_base.py`.

---

## Tech stack

**Frontend:** Next.js 14 App Router, TypeScript (strict), Tailwind (earth palette, 6px radius, no gradients/shadows), TanStack Query v5, react-hook-form + Zod, next-intl (`/en`, `/bn`), Recharts, Phosphor icons, Playwright.

**Backend:** FastAPI + Uvicorn, Pydantic v2 / pydantic-settings, requests, pandas/numpy for series work, pytest.

**Ops:** Root `docker-compose.yml` builds `frontend/Dockerfile` (Node 20) and `backend/Dockerfile` (Python 3.11).

---

## Quick start

### Backend

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

- API: [http://127.0.0.1:8000](http://127.0.0.1:8000)
- Health: [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health)
- Swagger: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- ReDoc: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

```powershell
pytest tests -v
```

### Frontend

```powershell
cd frontend
npm install
Copy-Item .env.example .env.local
npm run dev
```

UI: [http://localhost:3000](http://localhost:3000) (redirects into `/en` or `/bn`).

```powershell
npx tsc --noEmit
npm run lint
npx playwright test
```

### Docker (both)

From the repository root:

```powershell
docker compose up --build
```

- Frontend: `http://localhost:3000`
- Backend: `http://localhost:8000`

---

## Environment variables

**`backend/.env`** (copy from `backend/.env.example`)

| Variable | Purpose |
|---|---|
| `APP_HOST` / `APP_PORT` | Bind address (default `0.0.0.0:8000`) |
| `CORS_ORIGINS` | Comma-separated origins, or `*` |
| `EARTHDATA_USERNAME` / `EARTHDATA_PASSWORD` | NASA Earthdata for GPM |
| `DEFAULT_LATITUDE` / `DEFAULT_LONGITUDE` | Hooghly defaults |

**`frontend/.env.local`** (copy from `frontend/.env.example`)

| Variable | Default | Purpose |
|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | empty | Leave empty so the browser calls `/backend-api` on the Next.js origin (rewritten to FastAPI). Set a full URL only to talk to FastAPI directly. |
| `API_PROXY_TARGET` | `http://127.0.0.1:8000` | FastAPI origin used by the Next.js rewrite |
| `NEXT_PUBLIC_USE_MOCKS` | `false` | `true` skips the network and uses local fixtures |

On Vercel, set **Root Directory** to `frontend` (or keep the root `vercel.json`) and set `API_PROXY_TARGET` to the public FastAPI URL.

---

## Main API surface

Routers are mounted at `/` and `/api/v1`. Interactive schemas: `/docs`.

| Method | Path | Role |
|---|---|---|
| `GET` | `/` , `/health` | Service info and health |
| `POST` | `/api/v1/farmer/profile` | Validate farmer intake |
| `GET` | `/api/v1/nasa/power` , `/nasa/power/summary` | POWER time series / summary |
| `GET` | `/api/v1/nasa/smap/summary` | Soil moisture summary |
| `GET` | `/api/v1/nasa/gpm/summary` | GPM rainfall (or POWER fallback) |
| `POST` | `/api/v1/agriculture/process` | Phase 5 clean/integrate/indicators only |
| `POST` | `/api/v1/agriculture/recommendations` | Full Phase 5 + Phase 6 ranking |

Full request/response examples: [`backend/docs/API_DOCUMENTATION.md`](backend/docs/API_DOCUMENTATION.md) and the frontend contract [`frontend/docs/API_CONTRACT.md`](frontend/docs/API_CONTRACT.md).

---

## Documentation map

| Document | Audience |
|---|---|
| [`frontend/README.md`](frontend/README.md) | Frontend setup, UI rules, mock vs live API |
| [`frontend/docs/API_CONTRACT.md`](frontend/docs/API_CONTRACT.md) | Shared HTTP contract |
| [`frontend/docs/BACKEND_CHANGES.md`](frontend/docs/BACKEND_CHANGES.md) | CORS, routes, adapter notes |
| [`backend/docs/README.md`](backend/docs/README.md) | Backend doc index |
| [`backend/docs/ARCHITECTURE.md`](backend/docs/ARCHITECTURE.md) | Full system blueprint |
| [`backend/docs/BACKEND_SETUP.md`](backend/docs/BACKEND_SETUP.md) | Windows venv, uvicorn, pytest |
| [`backend/docs/DATA_PIPELINE.md`](backend/docs/DATA_PIPELINE.md) | Phase 5 formulas and NASA merge rules |
| [`backend/docs/CROP_RULES_REFERENCE.md`](backend/docs/CROP_RULES_REFERENCE.md) | Crop catalog and scoring citations |
| [`backend/docs/PRD.md`](backend/docs/PRD.md) | Product requirements |

---

## Disclaimer

AgriShift AI is a decision-support tool. Suitability scores are rule-based indices, not probabilities of harvest or income. Follow local extension advice and field conditions before planting or irrigating.
