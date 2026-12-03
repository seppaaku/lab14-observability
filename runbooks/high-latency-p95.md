# Runbook: HighLatencyP95

**Severity:** ticket (not a page — slow, but working) · **Owner:** lab14-app on-call

## What it means
p95 latency of `lab14-app` is above **0.5 s** for **1 minute**: 5 % of requests are slower than half a second.

Rule: `job:http_request_duration_seconds:p95_1m{job="lab14-app"} > 0.5`

## What to check
1. Grafana → *lab14 — RED* → *Duration — p50 / p95* and *p95 by route*: all routes or one?
   ```promql
   histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="lab14-app"}[1m])))
   ```
2. Recent change? `kubectl -n lab14 get deploy lab14-app -o jsonpath='{.spec.template.spec.containers[0].env}'` (e.g. `SLOW_MS`).
3. Slow requests in the logs:
   ```logql
   {service="lab14-app"} | json | duration_ms > 500 | line_format "{{.duration_ms}}ms {{.path}} {{.request_id}}"
   ```
4. CPU throttling / memory: Grafana → *Kubernetes / Compute Resources / Namespace (Pods)*, namespace `lab14`.

## How to fix
Roll back the change (`kubectl -n lab14 rollout undo deploy/lab14-app` or `kubectl apply -k .`),
or scale out (`--replicas=3`) if it is load. Done when the webhook prints `[RESOLVED] HighLatencyP95`.
