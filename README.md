# lab14-observability

Practice 14 — Observability: metrics, dashboards, alerts and logs.

**Student:** Miramuly Zharaskhan (s23067305)

## Layout

| Path | What |
|------|------|
| `app/` | Flask service with RED metrics (`http_requests_total`, `http_request_duration_seconds`) and JSON logs with `request_id`; fault switch via `ERROR_RATE` / `SLOW_MS` or `POST /chaos` |
| `monitoring/` | Monitoring config; `receiver.py` — webhook stand-in that prints Alertmanager notifications |
| `dashboards/lab14.json` | RED dashboard as code (Grafana) |
| `runbooks/` | Runbooks for the alerts |

## Quick start (Part 0)

```bash
docker build -t lab14-app:1.0.0 app
docker run --rm -d --name lab14-test -p 127.0.0.1:8001:8000 lab14-app:1.0.0
for i in $(seq 20); do curl -s -o /dev/null localhost:8001/api/orders; done
curl -si localhost:8001/api/orders | grep -i x-request-id
curl -s localhost:8001/metrics | grep -E '^http_requests_total|_count'
docker logs lab14-test | tail -2
docker rm -f lab14-test
```
