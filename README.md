# Autonomous Navigation for Ships

An autonomous ship navigation system implementing **COLREG 1972** (International
Regulations for Preventing Collisions at Sea) compliance, multi-sensor situational
awareness, collision avoidance, and an independent safety-supervision layer. The
system is built around a multi-agent architecture coordinated by an orchestrator,
with a FastAPI-based remote operations interface for monitoring and control.

## How it works

The system runs several independent agents concurrently, each producing
maneuver recommendations every cycle. The `AgentOrchestrator` collects these
commands, resolves conflicts by priority, and applies safety vetoes before any
command takes effect.

| Agent | Priority | Responsibility |
|---|---|---|
| `SafetyMonitorAgent` | 100 | Absolute veto power over any command |
| `COLREGAgent` | 90 | Regulatory compliance — Rules of the Road |
| `SituationAwarenessAgent` | 80 | Sensor fusion, target tracking, alarms |
| `NavigationAgent` | 50 | Route/waypoint following |

On top of the agents sits a `SafetySupervisor`, an independent hard-limit
enforcement layer (IEC 61508 SIL-3 pattern) that can override any resolved
command, and a `VoyageDataRecorder` (VDR) that logs every navigational
snapshot for IMO-compliant audit trails.

### Core modules

- **`src/agents/`** — Agent implementations and the orchestrator that
  arbitrates between them.
- **`src/colreg/`** — COLREG 1972 rule logic: encounter classification
  (head-on, crossing, overtaking) and give-way/stand-on resolution.
- **`src/collision_avoidance/`** — CPA/TCPA (Closest Point of Approach / Time
  to CPA) calculations and avoidance-maneuver planning.
- **`src/navigation/`** — Route planning and path following (line-of-sight
  guidance).
- **`src/sensors/`** — Multi-sensor fusion combining RADAR and AIS into
  unified target tracks.
- **`src/safety/`** — Independent safety supervisor and emergency-stop
  handling.
- **`src/logging/`** — Voyage Data Recorder (VDR) for compliance logging.
- **`src/remote/`** — FastAPI app exposing REST endpoints and a WebSocket
  telemetry stream for remote monitoring/control.
- **`src/core/`** — Shared types (Pydantic models), configuration loading,
  constants, and geo utilities.

## Requirements

- Python 3.12+
- pip (or [Docker](https://www.docker.com/) for containerized setup)

## Setup

### 1. Clone and create a virtual environment

```bash
git clone <repo-url>
cd Autonomous-Navigation-for-Ships
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

Or, using the project's `pyproject.toml` (includes dev/test extras):

```bash
pip install -e ".[dev]"
```

### 3. Configure the ship

Vessel parameters, safety thresholds, sensor ranges, and remote-ops settings
are defined in [`config/ship.yaml`](config/ship.yaml). Copy and adjust it for
your own vessel, or override via environment variables (see below).

### 4. Run the system

```bash
python -m src.main
```

Environment variables:

| Variable | Description | Default |
|---|---|---|
| `CONFIG_PATH` | Path to the ship config YAML | `config/ship.yaml` |
| `API_HOST` | Remote ops API bind address | from config |
| `API_PORT` | Remote ops API port | from config |

This starts the agent orchestrator, the safety supervisor, the VDR, and the
FastAPI remote operations server concurrently.

### 5. Run tests

```bash
pytest
```

## Running with Docker

A multi-stage `Dockerfile` and `docker-compose.yml` (with Prometheus and
Grafana for monitoring) are provided under [`docker/`](docker/):

```bash
cd docker
docker compose up --build
```

This exposes:

- `8080` — REST API / health check (`/health`)
- `8081` — WebSocket telemetry port
- `9090` — Prometheus
- `3000` — Grafana (default admin password: `shipnav`, change before any
  real deployment)

## Remote Operations API

Once running, the system exposes:

- `GET /api/v1/status` — system and agent health
- `GET /api/v1/targets` — currently tracked vessels with CPA/TCPA
- `GET /api/v1/route` — active route and waypoints
- `GET /api/v1/alarms` — active alarms
- `POST /api/v1/route` — upload a new route (requires bearer auth)
- `POST /api/v1/mode` — change navigation mode (requires bearer auth)
- `POST /api/v1/emergency/stop` — trigger an emergency stop (requires bearer auth)
- `WS /ws/telemetry` — live telemetry stream (own ship state, targets,
  alarms, active commands)

Authentication uses JWT bearer tokens (HS256). Set a strong secret via
environment configuration before deploying — the default secret in
`src/remote/api.py` is for local development only.

## Disclaimer

This is a software simulation/reference implementation of COLREG-based
navigation logic and is **not certified for real-world vessel control**. Any
deployment on an actual vessel requires independent verification, regulatory
approval, and certified safety systems beyond what is implemented here.
