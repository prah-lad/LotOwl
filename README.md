# LotOwl — Smart Parking Prototype

**Status: hackathon prototype.** LotOwl connects parking-sensor events to per-lot occupancy and a Leaflet campus map. Built during HackYSU 2026 with a three-person team. Prahlad Regmi's portfolio contribution focuses on the Flask backend and REST API integration.

## Implemented workflow

1. A configured sensor sends its device ID and detection accuracy.
2. Flask maps the device to a lot and its entry/exit role.
3. Valid events update the lot's occupancy state.
4. The map and summary interface request the updated availability.

The current operational storage is JSON-backed. Database connectivity helpers are present, but connectivity checks alone do not migrate occupancy storage to MySQL.

## Run locally

Use a Python virtual environment and install the repository dependencies:

```sh
pip install -r requirements.txt
python main.py
```

Open `http://localhost:8000/`. The default development configuration binds to `0.0.0.0`; `HOST`, `PORT`, and `FLASK_DEBUG` can override it.

## API surface

| Route | Purpose |
|---|---|
| `GET /sensors` | Configured sensor mappings |
| `GET /lots` | Current lot state |
| `GET /lots/<lot_id>` | One lot's availability |
| `GET /summary` | Aggregate parking summary |
| `POST /update` | Process a sensor detection event |
| `POST /reset` | Reset prototype occupancy counts |
| `GET /db-status` | Development database connectivity diagnostic |

Example event for a device present in `sensors.json`:

```sh
curl -X POST http://localhost:8000/update \
  -H 'Content-Type: application/json' \
  -d '{"deviceId":1,"accuracy":0.95}'
```

`MIN_DETECTION_ACCURACY` controls the acceptance threshold; the code defaults to `0.50`. Inspect `/update` in `main.py` for validation and boundary handling.

## Data and files

- `sensors.json`: device-to-lot mapping and entry/exit roles.
- `lots.json`: capacity, occupied count, and last-update state.
- `main.py`: Flask routes and JSON persistence.
- `config/db_config.py`: database connection configuration.
- `templates/` and `static/`: web interface.
- Arduino `.ino` files: sensor-side code.

`DATA_DIR` can relocate runtime JSON files. The file lock is process-local; atomic replacement protects individual writes but does not provide multi-process transactional event handling.

## Analytical scope and limitations

The prototype demonstrates operational data collection and availability reporting. It does not yet publish a historical occupancy study, measured sensor accuracy, or evidence of reduced parking-search time. Historical trend analysis would need a retained, timestamped event log and documented missing/duplicate-event handling.

A next analysis could compare occupancy by hour and lot, monitor invalid sensor events, and quantify missing coverage. Treat these as proposed extensions until implemented and evaluated.

Reset and diagnostic routes are development features and need protection before public deployment; the diagnostic may return connection details. Disable debug mode for deployment. Review shared-state handling before using multiple worker processes.

[Portfolio](https://prah-lad.github.io/)
