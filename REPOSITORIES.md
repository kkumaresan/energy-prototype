# Repository Breakdown

## Multi-Repo Strategy

Each service is an independent repository with its own Dockerfile, CI, and versioning.
Services communicate via MQTT (pub/sub) and REST (request/response).

---

## 1. `energy-data-collector` (Python)

**Purpose**: Reads sensor data from factory floor, publishes to MQTT.

```
energy-data-collector/
├── src/
│   ├── collectors/
│   │   ├── modbus_collector.py      # Modbus TCP/RTU client
│   │   ├── opcua_collector.py       # OPC-UA client
│   │   └── simulator.py            # Synthetic data generator
│   ├── mqtt/
│   │   └── publisher.py            # MQTT publish logic
│   ├── config/
│   │   ├── machines.yaml           # Machine registry (IDs, types, protocols)
│   │   └── settings.py             # App configuration
│   └── main.py
├── tests/
├── Dockerfile
├── pyproject.toml
└── README.md
```

**Key dependencies**: `pymodbus`, `asyncua`, `paho-mqtt`, `pyyaml`

**Machine config example** (`machines.yaml`):
```yaml
machines:
  - id: CNC_01
    type: cnc
    protocol: modbus
    address: 192.168.1.10
    port: 502
    registers:
      power_kw: { address: 100, type: float32 }
      current: { address: 102, type: float32 }
      voltage: { address: 104, type: float32 }
  - id: COMP_01
    type: compressor
    protocol: opcua
    endpoint: opc.tcp://192.168.1.20:4840
    nodes:
      power_kw: "ns=2;s=Power"
      pressure: "ns=2;s=Pressure"
```

---

## 2. `energy-ingestion-service` (Python)

**Purpose**: Subscribes to MQTT, validates data, writes to InfluxDB.

```
energy-ingestion-service/
├── src/
│   ├── subscribers/
│   │   └── mqtt_subscriber.py
│   ├── validation/
│   │   └── schema.py               # Message validation (pydantic)
│   ├── storage/
│   │   └── influxdb_writer.py      # Batch writes to InfluxDB
│   ├── config/
│   │   └── settings.py
│   └── main.py
├── tests/
├── Dockerfile
├── pyproject.toml
└── README.md
```

**Key dependencies**: `paho-mqtt`, `influxdb-client`, `pydantic`

---

## 3. `energy-analytics-service` (Python)

**Purpose**: Scheduled jobs that compute analytics from InfluxDB data.

```
energy-analytics-service/
├── src/
│   ├── jobs/
│   │   ├── energy_aggregation.py   # Hourly/daily/shift rollups
│   │   ├── idle_detection.py       # Detect idle machines
│   │   ├── peak_demand.py          # Track peak demand windows
│   │   └── cost_estimation.py      # Apply tariff rates
│   ├── scheduler/
│   │   └── cron.py                 # APScheduler job runner
│   ├── storage/
│   │   └── influxdb_client.py
│   ├── config/
│   │   ├── tariffs.yaml            # Energy tariff rates
│   │   └── settings.py
│   └── main.py
├── tests/
├── Dockerfile
├── pyproject.toml
└── README.md
```

**Key dependencies**: `influxdb-client`, `pandas`, `apscheduler`

---

## 4. `energy-ml-service` (Python)

**Purpose**: ML models for anomaly detection, forecasting, efficiency scoring.

```
energy-ml-service/
├── src/
│   ├── models/
│   │   ├── anomaly/
│   │   │   ├── isolation_forest.py
│   │   │   └── autoencoder.py       # v2
│   │   ├── forecast/
│   │   │   ├── prophet_model.py
│   │   │   └── lstm_model.py        # v2
│   │   └── efficiency/
│   │       └── scorer.py
│   ├── training/
│   │   ├── trainer.py              # Model training pipeline
│   │   └── data_loader.py          # Load from InfluxDB
│   ├── inference/
│   │   └── predictor.py            # Run predictions
│   ├── api/
│   │   └── routes.py               # FastAPI endpoints for internal use
│   ├── config/
│   │   └── settings.py
│   └── main.py
├── models/                          # Serialized model artifacts
├── tests/
├── Dockerfile
├── pyproject.toml
└── README.md
```

**Key dependencies**: `scikit-learn`, `prophet`, `torch`, `fastapi`, `influxdb-client`

**Internal API** (called by api-gateway):
```
GET  /ml/anomalies?machine_id=CNC_01&hours=24
GET  /ml/forecast?machine_id=CNC_01&horizon=24h
GET  /ml/efficiency?machine_id=CNC_01
POST /ml/train/anomaly
POST /ml/train/forecast
```

---

## 5. `energy-optimization-service` (Python)

**Purpose**: Constraint optimization for energy savings recommendations.

```
energy-optimization-service/
├── src/
│   ├── optimizers/
│   │   ├── compressor.py           # Compressor setpoint optimization
│   │   ├── scheduling.py           # Production schedule optimization
│   │   └── peak_reduction.py       # Peak demand reduction
│   ├── rules/
│   │   └── rule_engine.py          # Rule-based recommendations
│   ├── api/
│   │   └── routes.py               # FastAPI endpoints
│   ├── config/
│   │   ├── constraints.yaml        # Machine constraints, safety limits
│   │   └── settings.py
│   └── main.py
├── tests/
├── Dockerfile
├── pyproject.toml
└── README.md
```

**Key dependencies**: `ortools`, `pyomo`, `fastapi`, `influxdb-client`

**Internal API**:
```
GET  /optimization/suggestions
GET  /optimization/compressor?machine_id=COMP_01
GET  /optimization/schedule
```

---

## 6. `energy-alert-service` (Python)

**Purpose**: Monitors metrics, triggers alerts via multiple channels.

```
energy-alert-service/
├── src/
│   ├── rules/
│   │   └── alert_rules.py          # Configurable alert conditions
│   ├── channels/
│   │   ├── email.py
│   │   ├── slack.py
│   │   └── webhook.py
│   ├── monitor/
│   │   └── watcher.py              # Polls InfluxDB for alert conditions
│   ├── config/
│   │   ├── alerts.yaml             # Alert rule definitions
│   │   └── settings.py
│   └── main.py
├── tests/
├── Dockerfile
├── pyproject.toml
└── README.md
```

**Key dependencies**: `influxdb-client`, `apscheduler`, `httpx`

**Alert rules example** (`alerts.yaml`):
```yaml
rules:
  - name: energy_spike
    condition: "power_kw > baseline * 1.5"
    duration: 5m
    severity: warning
    channels: [slack, email]

  - name: idle_machine
    condition: "status == 'idle' AND power_kw > 0.5"
    duration: 60m
    severity: info
    channels: [slack]

  - name: power_factor_drop
    condition: "power_factor < 0.85"
    duration: 10m
    severity: critical
    channels: [slack, email]
```

---

## 7. `energy-api-gateway` (TypeScript)

**Purpose**: Public-facing REST API, aggregates internal services.

```
energy-api-gateway/
├── src/
│   ├── routes/
│   │   ├── machines.ts
│   │   ├── energy.ts
│   │   ├── alerts.ts
│   │   ├── optimization.ts
│   │   └── health.ts
│   ├── middleware/
│   │   ├── auth.ts                 # JWT verification
│   │   ├── rateLimiter.ts
│   │   └── errorHandler.ts
│   ├── services/
│   │   ├── influxService.ts        # Direct InfluxDB queries
│   │   ├── mlServiceClient.ts      # HTTP client to ml-service
│   │   └── optimizationClient.ts   # HTTP client to optimization-service
│   ├── websocket/
│   │   └── alertStream.ts          # WebSocket for live alerts
│   ├── config/
│   │   └── index.ts
│   └── app.ts
├── tests/
├── Dockerfile
├── package.json
├── tsconfig.json
└── README.md
```

**Key dependencies**: `fastify`, `@influxdata/influxdb-client`, `jsonwebtoken`, `ws`

**Public API**:
```
GET  /api/v1/machines
GET  /api/v1/machines/:id
GET  /api/v1/machines/:id/energy?from=&to=
GET  /api/v1/machines/:id/efficiency
GET  /api/v1/energy/usage?period=daily|hourly|shift
GET  /api/v1/energy/forecast?horizon=24h|7d
GET  /api/v1/energy/cost?from=&to=
GET  /api/v1/alerts?severity=&status=
GET  /api/v1/optimization/suggestions
WS   /ws/alerts
```

---

## 8. `energy-platform-deploy`

**Purpose**: Docker Compose configs, Grafana provisioning, infrastructure.

```
energy-platform-deploy/
├── docker-compose.yml              # Full stack
├── docker-compose.dev.yml          # Development overrides
├── .env.example
├── mosquitto/
│   └── mosquitto.conf
├── influxdb/
│   └── setup.sh                    # Bucket/token initialization
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── influxdb.yaml
│   │   └── dashboards/
│   │       └── dashboard.yaml
│   └── dashboards/
│       ├── machine-energy.json
│       ├── shift-analysis.json
│       ├── anomaly-alerts.json
│       ├── efficiency-scores.json
│       └── optimization.json
├── scripts/
│   ├── start.sh
│   ├── stop.sh
│   └── seed-data.sh
└── README.md
```

---

## 9. `energy-prototype` (this repo)

**Purpose**: Architecture docs, shared schemas, project coordination.

```
energy-prototype/
├── ARCHITECTURE.md
├── REPOSITORIES.md
├── schemas/
│   ├── mqtt-message.schema.json    # Shared MQTT message schema
│   └── api-response.schema.json    # Shared API response format
├── docs/
│   ├── data-flow.md
│   ├── deployment-guide.md
│   └── ml-models.md
└── README.md
```

---

## 10. Inter-Service Communication

```
┌─────────────────┐     MQTT      ┌──────────────────┐
│  data-collector  │──────────────▶│ ingestion-service│
└─────────────────┘               └────────┬─────────┘
                                           │ writes
                                           ▼
                                    ┌─────────────┐
                                    │   InfluxDB   │◀── reads ── all services
                                    └─────────────┘
                                           ▲
           ┌───────────────────────────────┼──────────────────┐
           │                               │                  │
  ┌────────┴────────┐   ┌────────────┐   ┌┴──────────────┐   │
  │analytics-service│   │ ml-service │   │ optimization  │   │
  └─────────────────┘   └──────┬─────┘   └───────┬───────┘   │
                               │ HTTP            │ HTTP       │
                               ▼                 ▼            │
                        ┌──────────────────────────┐          │
                        │     api-gateway (TS)     │──reads──┘
                        └──────────┬───────────────┘
                                   │
                                   ▼
                             ┌──────────┐
                             │ Grafana  │
                             └──────────┘
```

**Protocol choices**:
- **MQTT**: Sensor data (high throughput, pub/sub)
- **HTTP/REST**: Service-to-service calls (request/response)
- **WebSocket**: Real-time alerts to dashboard
- **InfluxDB queries**: All services read directly from InfluxDB
