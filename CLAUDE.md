# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Docker Compose-based monitoring stack with three services:
- **Prometheus** (port 9090) — metrics collection and time-series storage
- **Grafana** (port 3000) — visualization and dashboarding (admin/admin)
- **AlertManager** (port 9093) — alert routing and management

## Commands

```bash
# Start all services in the background
docker-compose up -d

# Stop all services
docker-compose down

# View logs
docker-compose logs -f [prometheus|grafana|alertmanager]

# Reload Prometheus config without restarting (web lifecycle is enabled)
curl -X POST http://localhost:9090/-/reload
```

## Architecture

All three services run on a custom bridge network called `monitoring`. Grafana depends on Prometheus and connects to it at `http://prometheus:9090`.

Configuration is file-based and mounted into containers:
- `prometheus/prometheus.yml` — scrape targets (15s interval) and alertmanager endpoint
- `prometheus/rules/` — alert rule files evaluated every 15s
- `prometheus/alertmanager.yml` — alert routing (groups by alert name, 12h repeat interval)
- `grafana/provisioning/datasources/` — auto-configures Prometheus as default datasource
- `grafana/provisioning/dashboards/` — dashboard provider config (dashboards loaded from this directory)

Data persists across restarts via named Docker volumes: `prometheus_data` and `grafana_data`.

## Extending the Stack

**Adding scrape targets:** Edit `prometheus/prometheus.yml` under `scrape_configs`. Comments in the file show examples for Node Exporter and apps accessible via `host.docker.internal`.

**Adding dashboards:** Place `.json` dashboard files in `grafana/provisioning/dashboards/`.

**Enabling Slack alerts:** Uncomment and configure the Slack receiver in `prometheus/alertmanager.yml`.

**Active alert rules** are in `prometheus/rules/alert.rules.yml`:
- `InstanceDown` — fires when any target is unreachable for 1 minute
- `HighErrorRate` (commented out) — template for HTTP 5xx rate alerting

Configuration comments are written in Korean.
