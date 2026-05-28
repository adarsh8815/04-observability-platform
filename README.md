# 📊 Project 4: Full-Stack Observability Platform (PLG + ELK + Jaeger)

[![Prometheus](https://img.shields.io/badge/Prometheus-2.48-orange)](https://prometheus.io)
[![Grafana](https://img.shields.io/badge/Grafana-10.2-yellow)](https://grafana.com)
[![Elasticsearch](https://img.shields.io/badge/Elastic-8.11-blue)](https://elastic.co)

## 🏗️ Architecture - Three Pillars of Observability

```
Application
     │
     ├──── METRICS ────→ Prometheus ──→ Grafana (Dashboards)
     │                       │                    │
     │                  Alertmanager        PagerDuty/Slack
     │
     ├──── LOGS ───────→ Filebeat ──→ Logstash ──→ Elasticsearch ──→ Kibana
     │
     └──── TRACES ─────→ OTLP ──→ Jaeger ──→ Grafana (Trace UI)
                                      │
                              Grafana Tempo
```

## 🎯 What's Included

### Metrics (Prometheus Stack)
- Prometheus with 30-day retention
- SLO-based alerting rules
- Node Exporter (OS metrics)
- cAdvisor (container metrics)
- Blackbox Exporter (endpoint monitoring)
- AlertManager with PagerDuty + Slack routing

### Logging (ELK Stack)
- Elasticsearch 8.x with security enabled
- Logstash with JSON parsing + GeoIP
- Kibana with pre-built dashboards
- Log noise reduction (drop health checks)
- Structured log parsing (trace_id extraction)

### Tracing (Jaeger)
- Jaeger All-in-One with OTLP support
- OpenTelemetry compatible
- Grafana datasource integration
- Trace-to-logs correlation

## 🚀 Quick Start

```bash
# Start full observability stack
docker-compose up -d

# Wait for services to be ready (~2 min)
./scripts/wait-for-stack.sh

# Access services:
open http://localhost:3000   # Grafana (admin/admin@123)
open http://localhost:9090   # Prometheus
open http://localhost:5601   # Kibana
open http://localhost:16686  # Jaeger UI

# Import sample dashboards
./scripts/import-dashboards.sh
```

## 📊 Pre-built Grafana Dashboards

1. **Application Overview** - Request rate, error rate, latency (RED metrics)
2. **Infrastructure** - CPU, memory, disk, network per node
3. **Kubernetes** - Pod status, resource usage, restarts
4. **SLO Dashboard** - Availability %, error budget burn
5. **Database** - Query rate, connection pool, slow queries
6. **JVM/Python** - GC metrics, heap, thread count

## 🔔 Alert Rules

- Service Down (1m)
- High Error Rate >5% (2m)
- High Latency P95 >2s (5m)
- SLO Breach <99.9% (5m)
- Error Budget burning fast (1h)
- Elasticsearch cluster health RED

## 📚 Learning Objectives

1. ✅ Prometheus data model + PromQL
2. ✅ SLO/SLA/Error Budget concepts
3. ✅ Grafana dashboard design
4. ✅ ELK stack pipeline (Logstash filters)
5. ✅ Distributed tracing with Jaeger/OTLP
6. ✅ Alert routing and escalation
7. ✅ Three pillars of observability
8. ✅ Correlation: traces → logs → metrics
