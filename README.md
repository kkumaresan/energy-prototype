# Energy Optimization Platform

AI-driven energy optimization system for SME factories. Ingests sensor telemetry, analyzes energy patterns, detects inefficiencies, and recommends optimizations.

## Architecture

See [ARCHITECTURE.md](./ARCHITECTURE.md) for full system design.

## Repositories

See [REPOSITORIES.md](./REPOSITORIES.md) for detailed service breakdown.

| Repository | Language | Purpose |
|---|---|---|
| `energy-data-collector` | Python | Modbus/OPC-UA/Simulator → MQTT |
| `energy-ingestion-service` | Python | MQTT → InfluxDB |
| `energy-analytics-service` | Python | Aggregations, idle detection |
| `energy-ml-service` | Python | Anomaly detection, forecasting, scoring |
| `energy-optimization-service` | Python | OR-Tools optimization engine |
| `energy-alert-service` | Python | Alert rules, notifications |
| `energy-api-gateway` | TypeScript | REST API, WebSocket, auth |
| `energy-platform-deploy` | YAML | Docker Compose, Grafana configs |
| `energy-prototype` (this) | Mixed | Architecture docs, shared schemas |

## Shared Schemas

- [`schemas/mqtt-message.schema.json`](./schemas/mqtt-message.schema.json) — MQTT message format
- [`schemas/api-response.schema.json`](./schemas/api-response.schema.json) — API response envelope

## Quick Start

1. Clone `energy-platform-deploy`
2. Run `docker compose up -d`
3. Open Grafana at `http://localhost:3000`
4. Data collector starts in simulator mode by default

## Development Phases

1. **Data Infrastructure** — Pipeline with synthetic data, Grafana dashboards
2. **Analytics & API** — Aggregation, idle detection, REST API
3. **AI/ML Models** — Anomaly detection, forecasting, efficiency scoring
4. **Optimization & Alerts** — Recommendations, multi-channel alerts
5. **Real Sensors** — Modbus/OPC-UA integration, field deployment
