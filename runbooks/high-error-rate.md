# Runbook: HighErrorRate

**Severity:** page · **Owner:** lab14-app on-call (Miramuly Zharaskhan)

## What it means
More than **2 %** of requests to `lab14-app` return **5xx** for at least **1 minute**,
while the service gets more than 0.5 req/s (so a single failed request on an idle
service does not page).

Rule: `job:http_errors:ratio_rate1m > 0.02 and job:http_requests:rate1m > 0.5`

## Impact
Users get errors from `/api/orders` — orders do not load. Every minute of this burns the error budget.

## What to check, in this order
1. **How bad and since when** — Grafana → *lab14 — RED* → panel *Errors — 5xx ratio*, or in Prometheus:
   ```promql
   job:http_errors:ratio_rate1m{job="lab14-app"}
   sum by (route, status) (rate(http_requests_total{job="lab14-app", status=~"5.."}[1m]))
   ```
   One route or all? One status code or several?
2. **Did something just change?** A new rollout or env change is the most common cause:
   ```bash
   kubectl -n lab14 rollout history deploy/lab14-app
   kubectl -n lab14 get deploy lab14-app -o jsonpath='{.spec.template.spec.containers[0].env}'
   ```
3. **Are all pods healthy?**
   ```bash
   kubectl -n lab14 get pods -o wide
   ```
4. **What do the errors say** — Grafana → Explore → Loki:
   ```logql
   {service="lab14-app"} | json | status >= 500
   sum by (pod) (count_over_time({service="lab14-app", namespace="lab14"} | json | level="ERROR" [5m]))
   ```
   Take one `request_id` from a 503 line and follow it: `{service="lab14-app"} |= "<request_id>"`
   (you get the cause line, e.g. `database timeout`, plus the request summary).

## How to fix
- **Bad config / release** (e.g. `ERROR_RATE` set on the Deployment): roll back
  ```bash
  kubectl -n lab14 rollout undo deploy/lab14-app
  # or restore the manifest from git — it is the source of truth:
  kubectl apply -k .
  ```
- **Only one pod fails:** delete it, the Deployment recreates it — `kubectl -n lab14 delete pod <pod>`.
- **Dependency (database) times out:** escalate, see below.

Done when the 5xx ratio is back under 2 % and the webhook prints `[RESOLVED] HighErrorRate`.

## Escalate to
Database / platform team if the errors are `database timeout` and no rollout happened in the last hour.
