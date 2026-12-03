# Runbook: AppDown

**Severity:** page · **Owner:** lab14-app on-call (Miramuly Zharaskhan)

## What it means
Prometheus cannot scrape `lab14-app` for **30 s**: a target is down (`up == 0`) **or there
are no targets at all** (`absent(up{job="lab14-app"})` — e.g. the Deployment was scaled to 0,
or the ServiceMonitor no longer matches the Service).

While AppDown fires, `HighErrorRate` and `HighLatencyP95` are **inhibited** in Alertmanager —
the app being down is the one message that matters.

## Impact
If all targets are gone, the service is fully unavailable. If one of two pods is down, capacity is halved.

## What to check, in this order
1. **Which targets** — Prometheus → *Status → Target health*, or:
   ```promql
   up{job="lab14-app"}
   ```
   Some `0`s → those pods are broken. Empty result → there are no pods / no discovery.
2. **Pods and Deployment**
   ```bash
   kubectl -n lab14 get deploy,pods -o wide
   kubectl -n lab14 describe pod -l app=lab14-app | tail -20     # ImagePullBackOff? Evicted? OOMKilled?
   kubectl -n lab14 logs deploy/lab14-app --tail=20
   ```
3. **Node problems** (we hit this in the lab: disk pressure evicted pods and garbage-collected the image)
   ```bash
   kubectl describe nodes | grep -E 'DiskPressure|Taints'
   kubectl get events -A --sort-by=.lastTimestamp | tail -20
   ```
4. **Discovery** — pods run but no target: check the ServiceMonitor ↔ Service ↔ pod chain
   (label `app: lab14-app`, port **name** `http`, label `release: monitoring` on the ServiceMonitor).

## How to fix
- **Scaled to 0 / deleted:** `kubectl -n lab14 scale deploy/lab14-app --replicas=2` or `kubectl apply -k .`
- **ImagePullBackOff on k3d:** re-import the image — `k3d image import lab14-app:1.0.0 -c lab14`, then delete the stuck pod.
- **Evicted / DiskPressure:** free disk space on the host, then delete the `Evicted` pods.
- **CrashLoopBackOff:** read the logs, roll back with `kubectl -n lab14 rollout undo deploy/lab14-app`.

Done when both targets are `UP` and the webhook prints `[RESOLVED] AppDown`.

## Escalate to
Platform / cluster team if nodes are `NotReady` or under pressure and you cannot free resources.
