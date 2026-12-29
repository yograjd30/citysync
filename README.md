# CitySync · Explore urban infrastructure cascades

**What happens when a heatwave stresses the power grid, water network and traffic signals together?** CitySync is a Bengaluru-inspired decision-support prototype that simulates those dependencies and lets a human compare interventions before choosing a response.

[Run locally](#run-locally) · [Reproduce the benchmark](#reproducible-simulation) · [Demo walkthrough](DEMO_SCRIPT.md) · [Security and limitations](#limitations-and-security)

**Scope:** 8 modeled zones, 24 infrastructure nodes, 5-minute simulation steps, and a 2-hour forecast horizon. All inputs and outcomes are simulated; no live municipal connection or production control exists.

![CitySync demo dashboard: simulated infrastructure state captured locally](docs/dashboard-demo.jpg)

## Try it in under five minutes

1. Run the two Node services below, then open http://localhost:5173/login.
2. Select **Evaluator Demo Mode (Instant Access)**. No account or keys needed in development.
3. Explore the dashboard, select a zone and inspect its dependent systems.
4. In Scenario Lab, compare a stressed baseline with an intervention using Future Fork.
5. Open Recommendations and inspect predicted stability gain; visit Model Info for model metrics. The cached evaluation works without Python.

## Reproducible simulation

A fixed synthetic heatwave (seed 42; step 110; severity 0.85; residential north; starts at step 100 for 40 steps) yields the following comparison using the same events, seed and step:

| Measurement | No intervention | Activate modeled backup pump, Downtown |
|---|---:|---:|
| Simulated stability index (0–100) | 48.8 | 50.1 |
| Stability gain | — | +1.3 points |
| Critical nodes eliminated | — | 0 |

This is a small, measured simulation improvement, not proof of real-world impact. Reproduce via the HTTP integration test in [backend/tests/api.test.js](backend/tests/api.test.js) or:

```sh
cd backend
node -e "const {rankInterventions}=require('./src/engine/interventions'); console.log(rankInterventions({seed:42,step:110,activeEvents:[{type:'heatwave',zoneId:'res_north',severity:0.85,startStep:100,durationSteps:40}]})[0])"
```

## How it works

```mermaid
flowchart LR
 UI[React / Vite] --> API[Express API]
 API --> SIM[Seeded simulation engine]
 SIM --> C[Coupling graph / intervention ranking]
 API --> ML[Optional FastAPI inference]
 ML --> RF[Random forest and isolation forest]
 API --> SNAP[Cached evaluation snapshot]
 API --> DB[Optional MongoDB or memory]
```

- Ripple Engine follows graph dependencies with modeled time lags.
- Future Fork compares intervention choices against a same-seed baseline.
- Early Warnings calculates predicted threshold breaches.
- Recommendations ranks simulated relief options; estimates of residents affected are modeled, not measured.
- Model Info exposes held-out evaluation and baseline comparisons.

### Data and evaluation

The simulator state is **Simulated**, graph recommendations are **Rule-based**, and scikit-learn predictions are **Trained ML / Synthetic**. The committed training script generates all weather and demand series using fixed-seed formulas. It does not load or independently calibrate against BTP, BESCOM, SLDC or real weather feeds. Traffic is hourly; power and water are 15-minute synthetic series. The chronological 70/15/15 split and trailing lag tests guard against target leakage; historical feature lags are sample counts, not hours. The RF model's tree prediction quantiles are exploratory uncertainty bounds, not calibrated confidence intervals. Test metrics assess recovery of synthetic patterns only.

## Run locally

Use Node.js 22 and npm. Python 3.11 is optional for live inference. No MongoDB server is required for the demo; the backend intentionally falls back to memory.

**Terminal 1** (from the repository root):

```sh
cd backend
npm ci
npm test
npm run dev
```

**Terminal 2** (from the repository root):

```sh
cd frontend
npm ci
npm run dev
```

**Optional Terminal 3**, for live ML training and inference:

```sh
cd backend/ml
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python train.py
python -m pytest -q
python -m uvicorn serve:app --host 127.0.0.1 --port 8000
```

The Express API runs at http://localhost:5000, frontend at http://localhost:5173, and optional FastAPI at http://localhost:8000. Training regenerates local model and evaluation artifacts. Avoid committing regenerated files unless you intend to update the published evaluation.

## Quality checks

- API and simulation: `cd backend && npm ci && npm test`
- Frontend: `cd frontend && npm ci && npm run build`
- ML: `cd backend/ml && python -m pip install -r requirements.txt && python train.py && python -m pytest -q`
- [CI workflow](.github/workflows/ci.yml) runs these checks on branches and pull requests.

## Project layout and contributions

- `backend/src/engine/`: simulation, coupling rules, interventions.
- `backend/src/routes/`: API contracts, scenarios, recommendation and ML proxy.
- `backend/ml/`: model training, evaluation and serving.
- `frontend/src/`: dashboard, graph, scenario lab, warnings and model information.

The repository history records code commits under Yograj D. For accurate individual role attribution, review [commit history](https://github.com/yograjd30/citysync/commits/) and the actual source; the repository does not establish a component-level ownership record. Contributions should be submitted as focused pull requests with tests and clear provenance information.

## Limitations and security

- Research/demo prototype only; never use simulated forecasts to operate actual critical infrastructure.
- Demo authentication is local by default; production requires an explicit CITYSYNC_ENABLE_DEMO_LOGIN=true for an isolated public simulator. Guests receive a non-admin token and cannot read or write persistent scenarios/playbooks; those routes require authentication. Shared non-guest data is not tenant-isolated. Do not connect this prototype to sensitive data.
- Production now refuses to start without a JWT_SECRET of at least 32 characters; use a randomly generated secret. ML credentials still need secure configuration. Never commit `.env`.
- Deployment requires real authentication/authorization, ownership isolation, input bounds and abuse protection, matching ML internal credentials, protected transport, and monitoring. Google OAuth is not verified end-to-end.
- The cached evaluation is not live inference; free-tier services may sleep. Do not claim AWS Quick integration: none is implemented by this repository.
- Real-world validation against independently sourced datasets, license review and uncertainty calibration remain open.
