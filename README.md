# The Flex Commute Finder (London & Paris)

Furnished apartment search and ranking tool for The Flex (`theflex.global`). Guests enter one or two destinations (workplace, campus, or split destinations for couples/flatmates) to rank apartments by door-to-door public transit time, transfer count, and monthly cost including fare zones.

Live deployment: [the-flex-commute.vercel.app](https://the-flex-commute.vercel.app)

## Architecture & Tech Stack

Runs on Vercel without external API keys or a database:

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, and Leaflet (CartoDB Positron tiles)
- **Backend:** Python FastAPI serverless API (`api/index.py`) served under `/api/*` with OpenAPI docs at `/api/docs`
- **Routing engine (`api/_backend/transit.py`):** Line-aware state-space Dijkstra graph across London (TfL Underground, Elizabeth Line, Windrush Overground, DLR) and Paris (RATP Métro and RER A/B):
  - Multi-station access and egress selection (top 4 walkable stations within 1.65 km)
  - Direct-walk fallback when walking is faster than rail
  - Peak (`08:30`) vs off-peak (`11:00`) headway wait and interchange modeling
  - Reverse-Dijkstra 15 / 30 / 45-minute transit isochrones rendered with union-opacity SVG panes
  - Multi-destination scoring (`Fairness Min-Max`, `Balanced Avg`, `Weekly Hybrid Days`)
  - Rent vs commute time-value breakdown with TfL/Navigo fare zones and Pareto frontier identification
- **Geocoding:** `/api/geocode` bounded OpenStreetMap Nominatim proxy for streets, campuses, offices, and postcodes in London or Paris
- **Deployment:** `vercel.json` serverless rewrites, multi-stage `Dockerfile`, and GitHub Actions CI (`.github/workflows/ci.yml`)

## Local Development

```bash
# 1. Install frontend dependencies
npm install

# 2. Start FastAPI backend (terminal 1)
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt uvicorn pytest httpx
uvicorn api.index:app --reload --port 8000

# 3. Start Vite dev server with /api proxy (terminal 2)
npm run dev
```

Open `http://localhost:5173` (FastAPI OpenAPI docs at `http://localhost:8000/api/docs`).

## Tests

```bash
pytest -v
npm run build
```

## Deploying to Vercel

Import the repository in Vercel (no environment variables needed). Vercel builds the Vite SPA to static assets and deploys `api/index.py` as a Python serverless function using `vercel.json`.
