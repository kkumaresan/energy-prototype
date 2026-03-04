# AI-Driven Energy Optimization Platform — Architecture Plan

## 1. Overview

An AI-driven energy optimization system for SME factories. Ingests sensor telemetry (power, current, voltage, temperature, machine status), analyzes energy patterns, detects inefficiencies, and recommends optimizations.

**Target**: Single factory pilot → Docker-based → future migration to k3s/Kubernetes.

---

## 2. Key Design Decisions

| Decision              | Choice                                      |
|-----------------------|---------------------------------------------|
| Deployment            | Single factory, Docker Compose (future k3s) |
| Protocols             | Modbus TCP/RTU + OPC-UA                     |
| Backend languages     | Python (ML/data) + TypeScript (API/gateway) |
| Data source (MVP)     | Synthetic data simulator                    |
| Dashboard             | Grafana                                     |
| Repo structure        | Multi-repo                                  |
| ML scope (MVP)        | All 4: anomaly, forecast, scoring, optimization |

---

## 3. System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    FACTORY FLOOR                        │
│  Power Meters ─┐                                       │
│  PLCs ─────────┤── Modbus TCP/RTU ──┐                  │
│  Sensors ──────┘   OPC-UA ──────────┤                  │
└─────────────────────────────────────┼──────────────────┘
                                      │
┌─────────────────────────────────────┼──────────────────┐
│              EDGE GATEWAY (Docker Host)                 │
│                                     ▼                  │
│  ┌──────────────────────────────────────────────┐      │
│  │        Data Collector Service (Python)        │      │
│  │  ┌─────────┐  ┌──────────┐  ┌────────────┐  │      │
│  │  │ Modbus  │  │  OPC-UA  │  │ Simulator  │  │      │
│  │  │ Client  │  │  Client  │  │ (dev mode) │  │      │
│  │  └────┬────┘  └────┬─────┘  └─────┬──────┘  │      │
│  │       └─────────────┴──────────────┘         │      │
│  │                     │ publish                │      │
│  └─────────────────────┼────────────────────────┘      │
│                        ▼                               │
│  ┌──────────────────────────────────────────────┐      │
│  │         MQTT Broker (Mosquitto/EMQX)         │      │
│  │                                              │      │
│  │  Topics:                                     │      │
│  │    factory/{factory_id}/machines/{id}/power   │      │
│  │    factory/{factory_id}/machines/{id}/status  │      │
│  │    factory/{factory_id}/utilities/{id}/data   │      │
│  └──────────────────┬───────────────────────────┘      │
│                     │ subscribe                        │
│                     ▼                                  │
│  ┌──────────────────────────────────────────────┐      │
│  │       Ingestion Service (Python)             │      │
│  │  • MQTT subscriber                           │      │
│  │  • Data validation & normalization           │      │
│  │  • Batch writes to InfluxDB                  │      │
│  │  • Dead letter queue for failed messages     │      │
│  └──────────────────┬───────────────────────────┘      │
│                     │ write                            │
│                     ▼                                  │
│  ┌──────────────────────────────────────────────┐      │
│  │         InfluxDB (Time-Series DB)            │      │
│  │                                              │      │
│  │  Measurements:                               │      │
│  │    machine_power: power_kw, current,         │      │
│  │                   voltage, pf, temperature   │      │
│  │    machine_status: state, runtime            │      │
│  │    utility_data: pressure, flow, temp        │      │
│  │                                              │      │
│  │  Retention: raw=30d, downsampled=1y          │      │
│  └──────────────────┬───────────────────────────┘      │
│                     │ query                            │
│                     ▼                                  │
│  ┌──────────────────────────────────────────────┐      │
│  │        Analytics Service (Python)            │      │
│  │  • Energy aggregation (hourly/daily/shift)   │      │
│  │  • Idle machine detection                    │      │
│  │  • Energy-per-product calculation            │      │
│  │  • Peak demand tracking                      │      │
│  └──────────────────┬───────────────────────────┘      │
│                     │                                  │
│                     ▼                                  │
│  ┌──────────────────────────────────────────────┐      │
│  │           ML Service (Python)                │      │
│  │  ┌────────────┐  ┌────────────────────┐      │      │
│  │  │  Anomaly   │  │  Energy Forecast   │      │      │
│  │  │ Detection  │  │  (Prophet/LSTM)    │      │      │
│  │  │ (IsoForest/│  └────────────────────┘      │      │
│  │  │ Autoencoder│  ┌────────────────────┐      │      │
│  │  └────────────┘  │ Efficiency Scoring │      │      │
│  │                  └────────────────────┘      │      │
│  └──────────────────┬───────────────────────────┘      │
│                     │                                  │
│                     ▼                                  │
│  ┌──────────────────────────────────────────────┐      │
│  │      Optimization Service (Python)           │      │
│  │  • Compressor optimization                   │      │
│  │  • Production scheduling suggestions         │      │
│  │  • Peak demand reduction                     │      │
│  │  • Google OR-Tools / Pyomo                   │      │
│  └──────────────────┬───────────────────────────┘      │
│                     │                                  │
│                     ▼                                  │
│  ┌──────────────────────────────────────────────┐      │
│  │       API Gateway (TypeScript/Node.js)       │      │
│  │  • REST API (Express/Fastify)                │      │
│  │  • Auth (JWT)                                │      │
│  │  • Rate limiting                             │      │
│  │  • WebSocket for real-time alerts            │      │
│  │                                              │      │
│  │  Endpoints:                                  │      │
│  │    GET  /api/v1/machines                     │      │
│  │    GET  /api/v1/machines/:id/energy           │      │
│  │    GET  /api/v1/energy/usage                  │      │
│  │    GET  /api/v1/energy/forecast               │      │
│  │    GET  /api/v1/alerts                        │      │
│  │    GET  /api/v1/optimization/suggestions      │      │
│  │    GET  /api/v1/machines/:id/efficiency        │      │
│  │    WS   /ws/alerts                            │      │
│  └──────────────────┬───────────────────────────┘      │
│                     │                                  │
│                     ▼                                  │
│  ┌──────────────────────────────────────────────┐      │
│  │              Grafana                         │      │
│  │  • Energy per machine (kWh/hr)               │      │
│  │  • Energy per shift                          │      │
│  │  • Peak demand timeline                      │      │
│  │  • Anomaly alerts                            │      │
│  │  • Machine efficiency scores                 │      │
│  │  • Compressor efficiency                     │      │
│  │  • Optimization suggestions panel            │      │
│  └──────────────────────────────────────────────┘      │
│                                                        │
│  ┌──────────────────────────────────────────────┐      │
│  │         Alert Service (Python)               │      │
│  │  • Energy spike alerts                       │      │
│  │  • Idle machine > threshold                  │      │
│  │  • Power factor drop                         │      │
│  │  • Channels: email, Slack, WhatsApp          │      │
│  └──────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────┘
```

---

## 4. Repository Structure (Multi-Repo)

Each service is its own repository, deployable independently via Docker.

| Repository                        | Language   | Purpose                                    |
|-----------------------------------|------------|--------------------------------------------|
| `energy-data-collector`           | Python     | Modbus/OPC-UA/Simulator → MQTT             |
| `energy-ingestion-service`        | Python     | MQTT → InfluxDB                            |
| `energy-analytics-service`        | Python     | Aggregations, idle detection, metrics       |
| `energy-ml-service`              | Python     | Anomaly detection, forecasting, scoring     |
| `energy-optimization-service`    | Python     | OR-Tools/Pyomo optimization engine          |
| `energy-alert-service`           | Python     | Alert rules, notification dispatch          |
| `energy-api-gateway`            | TypeScript | REST API, WebSocket, auth                   |
| `energy-platform-deploy`        | YAML/Shell | Docker Compose, Grafana dashboards, configs |
| `energy-prototype` (this repo)   | Mixed      | Architecture docs, shared schemas, specs    |

---

## 5. Data Schema

### MQTT Message Format

```json
{
  "factory_id": "factory_01",
  "machine_id": "CNC_01",
  "timestamp": "2026-03-04T10:20:00Z",
  "metrics": {
    "power_kw": 8.4,
    "voltage": 415,
    "current": 12.2,
    "power_factor": 0.92,
    "temperature": 65
  },
  "status": "running"
}
```

### InfluxDB Schema

**Measurement: `machine_power`**

| Field        | Type    | Description          |
|-------------|---------|----------------------|
| power_kw    | float   | Active power in kW   |
| current     | float   | Current in amps      |
| voltage     | float   | Voltage in volts     |
| power_factor| float   | Power factor 0-1     |
| temperature | float   | Temperature in °C    |

**Tags:** `factory_id`, `machine_id`, `machine_type`

**Measurement: `machine_status`**

| Field       | Type    | Description            |
|------------|---------|------------------------|
| state      | string  | running/idle/off/fault |
| runtime_min| float   | Minutes running        |

**Tags:** `factory_id`, `machine_id`

---

## 6. Tech Stack

| Layer           | Technology                    | Version    |
|-----------------|-------------------------------|------------|
| Edge protocols  | pymodbus, opcua-asyncio       | latest     |
| Messaging       | Eclipse Mosquitto             | 2.x        |
| Time-series DB  | InfluxDB                      | 2.x (OSS)  |
| ML framework    | scikit-learn, Prophet, PyTorch| latest     |
| Optimization    | Google OR-Tools, Pyomo        | latest     |
| API gateway     | Node.js + Fastify             | latest LTS |
| Dashboard       | Grafana                       | 11.x       |
| Containers      | Docker + Docker Compose       | latest     |
| Python          | 3.12+                         |            |
| Node.js         | 22 LTS                        |            |
| Alert channels  | nodemailer, Slack SDK         | latest     |

---

## 7. AI/ML Models Detail

### Model 1: Anomaly Detection
- **Input**: Rolling window of power_kw, current, voltage, temperature per machine
- **Algorithm**: Isolation Forest (MVP), Autoencoder (v2)
- **Output**: Anomaly score (0-1), binary anomaly flag
- **Training**: Unsupervised on 2+ weeks of baseline data
- **Retraining**: Weekly batch

### Model 2: Energy Forecasting
- **Input**: Historical energy consumption, time features (hour, day, shift)
- **Algorithm**: Prophet (MVP), LSTM (v2)
- **Output**: Predicted kWh for next 24h/7d at hourly granularity
- **Training**: Minimum 30 days historical data
- **Retraining**: Weekly

### Model 3: Efficiency Scoring
- **Input**: Power consumption, production output, machine specs
- **Algorithm**: Weighted scoring model (MVP), XGBoost regression (v2)
- **Output**: Efficiency score 0-100 per machine
- **Comparison**: Against manufacturer baseline and historical best

### Model 4: Optimization Engine
- **Input**: Machine schedules, energy tariffs, forecasted demand
- **Algorithm**: Linear programming (OR-Tools), constraint optimization
- **Output**: Scheduling suggestions, setpoint recommendations
- **Constraints**: Production deadlines, machine capacity, safety limits

---

## 8. Development Phases

### Phase 1 — Data Infrastructure & Simulator
**Goal**: Working pipeline with synthetic data.

- [ ] Set up `energy-platform-deploy` with Docker Compose
  - Mosquitto, InfluxDB, Grafana
- [ ] Build `energy-data-collector` with factory simulator
  - Generate realistic machine power profiles
  - Simulate CNC, compressors, HVAC, lighting
  - Include anomalies and idle periods in synthetic data
- [ ] Build `energy-ingestion-service`
  - MQTT subscriber → validate → batch write to InfluxDB
- [ ] Create initial Grafana dashboards
  - Real-time power per machine
  - Energy consumption over time

**Deliverable**: Live simulated energy monitoring dashboard

### Phase 2 — Analytics & API
**Goal**: Extract insights, expose via API.

- [ ] Build `energy-analytics-service`
  - Hourly/daily/shift energy aggregation
  - Idle machine detection (machine on but no production)
  - Peak demand tracking
  - Energy cost estimation (configurable tariff)
- [ ] Build `energy-api-gateway` (TypeScript)
  - REST endpoints for machines, energy, alerts
  - JWT authentication
  - WebSocket endpoint for real-time alerts
- [ ] Extend Grafana dashboards
  - Energy per shift
  - Idle time analysis
  - Daily energy reports

**Deliverable**: Analytics dashboard + REST API

### Phase 3 — AI/ML Models
**Goal**: Intelligent analysis.

- [ ] Build `energy-ml-service`
  - Anomaly detection (Isolation Forest)
  - Energy forecasting (Prophet)
  - Machine efficiency scoring
- [ ] Integrate ML outputs into API and Grafana
- [ ] Anomaly alerts in Grafana

**Deliverable**: ML-powered anomaly detection and forecasting

### Phase 4 — Optimization & Alerts
**Goal**: Actionable recommendations.

- [ ] Build `energy-optimization-service`
  - Compressor optimization rules
  - Schedule optimization (shift heavy loads off-peak)
  - Peak demand reduction suggestions
- [ ] Build `energy-alert-service`
  - Configurable alert rules
  - Multi-channel notifications (email, Slack)
- [ ] Optimization suggestions panel in Grafana

**Deliverable**: Full MVP with AI recommendations

### Phase 5 — Real Sensor Integration
**Goal**: Connect to actual factory hardware.

- [ ] Add Modbus TCP/RTU client to `energy-data-collector`
- [ ] Add OPC-UA client to `energy-data-collector`
- [ ] Field testing and calibration
- [ ] Data quality monitoring

**Deliverable**: Production-ready single-factory deployment

---

## 9. Docker Compose Services (MVP)

```yaml
services:
  mosquitto:
    image: eclipse-mosquitto:2
    ports: ["1883:1883", "9001:9001"]

  influxdb:
    image: influxdb:2
    ports: ["8086:8086"]
    volumes: [influxdb-data:/var/lib/influxdb2]

  grafana:
    image: grafana/grafana:11.0.0
    ports: ["3000:3000"]
    volumes: [grafana-data:/var/lib/grafana]

  data-collector:
    build: ../energy-data-collector
    depends_on: [mosquitto]
    environment:
      - MODE=simulator
      - MQTT_HOST=mosquitto

  ingestion:
    build: ../energy-ingestion-service
    depends_on: [mosquitto, influxdb]

  analytics:
    build: ../energy-analytics-service
    depends_on: [influxdb]

  ml-service:
    build: ../energy-ml-service
    depends_on: [influxdb]

  optimization:
    build: ../energy-optimization-service
    depends_on: [influxdb, ml-service]

  alert-service:
    build: ../energy-alert-service
    depends_on: [influxdb]

  api-gateway:
    build: ../energy-api-gateway
    ports: ["8080:8080"]
    depends_on: [influxdb, ml-service, optimization]
```

---

## 10. MVP Feature Checklist

| Feature                          | Phase | Priority |
|----------------------------------|-------|----------|
| Factory data simulator           | 1     | P0       |
| MQTT message pipeline            | 1     | P0       |
| InfluxDB storage                 | 1     | P0       |
| Real-time power dashboard        | 1     | P0       |
| Energy aggregation (hourly/daily)| 2     | P0       |
| Idle machine detection           | 2     | P0       |
| REST API                         | 2     | P0       |
| Anomaly detection                | 3     | P1       |
| Energy forecasting               | 3     | P1       |
| Efficiency scoring               | 3     | P1       |
| Compressor optimization          | 4     | P1       |
| Schedule optimization            | 4     | P2       |
| Alert notifications              | 4     | P1       |
| Modbus/OPC-UA integration        | 5     | P2       |

---

## 11. Future Considerations (Post-MVP)

- **Multi-tenant SaaS**: Add tenant isolation, onboarding, billing
- **k3s migration**: Move from Docker Compose to lightweight Kubernetes
- **Edge ML inference**: Run anomaly detection on edge (ONNX Runtime)
- **Digital twin**: 3D factory model with live energy overlay
- **Energy trading**: Optimize for time-of-use tariffs
- **Carbon tracking**: CO₂ emissions reporting
- **Mobile app**: Operator alerts and dashboards on mobile
