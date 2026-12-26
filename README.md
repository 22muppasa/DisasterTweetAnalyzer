# Disaster Tweet Triage

A research prototype for sorting short reports by priority and exploring their locations on a Leaflet map. The default walkthrough uses simulated posts. **Do not use it for emergency response.**

![Local dashboard showing simulated alerts and their locations, with the API offline](simulation.jpg)

[Classification and simulation](twitter_integration.py) · [FastAPI routes](enhanced_realtime_server.py) · [React dashboard](disaster-heatmap-dashboard/src/App.jsx) · [Model notes](MODEL.md)

## Try it locally

Clone with Python 3.11 and Node.js available. The dashboard can run on its own with built-in sample reports.

```sh
git clone https://github.com/22muppasa/DisasterTweetAnalyzer.git
cd DisasterTweetAnalyzer/disaster-heatmap-dashboard
npm install --legacy-peer-deps
npm run dev
```

Open the local address Vite prints. A sample alert has a priority, timestamp and location. Map tiles require a network connection. Simulation scores illustrate the interface.

### Add the simulation API

In a second terminal at the repository root, use a fresh Python environment. Run from a **new empty subdirectory** so the loader cannot pick up the repository’s pickle files by relative path. The service falls back to keyword matching.

```sh
python -m pip install fastapi==0.136.3 uvicorn==0.49.0 requests==2.32.5
mkdir demo-run
cd demo-run
python -m uvicorn enhanced_realtime_server:app --app-dir .. --host 127.0.0.1 --port 8002
```

Open [the local API explorer](http://127.0.0.1:8002/docs) and try `POST /predict` with `{"text":"Flood warning near the bridge"}`. In the keyword path, two matches produce `is_disaster: true`, `confidence: 0.7` and `priority_score: 0.85`. The score is a heuristic. “New library opens” returns a negative label. Check `/health` for the model state.

The dashboard calls port 8002. The separate provider integration on port 8003 is experimental and unnecessary for this demo. Keep credentials out of source control. Run locally only, as the prototype has permissive CORS and lacks production access controls.

## How it works

1. The simulation service generates posts. The dashboard also has sample data for offline use.
2. The backend classifies text, then computes a separate priority score. The classifier can use a trained model or keyword matching.
3. React sorts alerts and maps coordinates when available. A location inferred from text can be ambiguous.

Older setup and provider notes describe different configurations. Use this walkthrough for the current dashboard.
