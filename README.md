# LotOwl — Smart Parking Availability

LotOwl is a small demo web app that collects parking-sensor events from Arduino devices,
updates per-lot occupancy, and displays availability on a Leaflet map.

Features
- Accepts sensor posts (JSON) at `POST /update` with `{ "deviceId": <int>, "accuracy": <float> }`.
- Stores lot state (JSON-backed by default) and exposes `GET /lots` and `GET /lots/<lot_id>`.
- Simple frontend with a Leaflet map and a summary panel that polls for updates.
- Configurable sensors mapping in `sensors.json`.

Quickstart (local)

Requirements
- Python 3.8+
- Install dependencies:

```bash
pip install -r requirements.txt
```

Run locally

```bash
python main.py
# Open http://127.0.0.1:8000
```

Trigger a sensor update (accuracy must be greater than configured MIN_DETECTION_ACCURACY):

```bash
curl -H "Content-Type: application/json" \
  -d '{"deviceId":1,"accuracy":0.95}' \
  http://127.0.0.1:8000/update
```

Project structure
- `main.py` — Flask backend and API routes
- `sensors.json` — mapping from deviceId → lot_id and type (entry/exit)
- `lots.json` — stored lot state (max_capacity, occupied_count, last_updated)
- `templates/` and `static/` — frontend UI (Leaflet map)

Notes
- The project persists state to `lots.json` by default. For multi-instance deployments use a shared database (SQLite for single-instance dev, PostgreSQL/RDS for production).
- I can help migrate persistence to SQLite/Postgres and add migrations if you want.

License
- Add a license of your choice (MIT recommended for demos).
