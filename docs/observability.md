# Observability baseline

The patterns in `manifests/` give you metrics, logs, and traces wired up by default. This doc explains the *why* for each piece so the next engineer doesn't tear it out the first time they're on-call.

## Three pillars, mapped

| Pillar | Where it lives in this repo | Backend |
|---|---|---|
| Metrics | `06-service-monitor.yaml` — Prometheus Operator scrapes `port: metrics` | Prometheus → Grafana |
| Logs | `securityContext.runAsUser` + structured stdout — kubelet ships to CRI, your log shipper (Fluent Bit / Vector / Promtail) reads from there | Loki / ELK / Datadog |
| Traces | App is responsible for OTLP export — see [SLO alerts](#slo-alerts) for what we measure | Tempo / Jaeger / Datadog APM |

The repo deliberately doesn't include log shipper or trace collector YAMLs — those are cluster-wide concerns, not per-app. The pattern is: **app emits, platform collects.**

## SLO alerts

`06-service-monitor.yaml` ships three `PrometheusRule` alerts that should make it into every web service:

1. **`WebappHighErrorRate`** — 5xx rate > 1% for 10 minutes
2. **`WebappHighLatency`** — p99 latency > 1 second for 10 minutes
3. **`WebappPodRestarts`** — > 3 container restarts in 15 minutes

The 10-minute window is deliberate: shorter and you page on noise; longer and customers notice before you do. 1% error rate maps to the lower end of typical "two nines" availability — adjust to your actual SLO.

## What I'd add next, in priority order

1. **RED dashboard per service in Grafana** — Rate, Errors, Duration. One template, dropdown for service. Avoid the "every team builds their own dashboard" anti-pattern.
2. **Burn-rate alerts** instead of static thresholds — alert when you're burning your error budget faster than sustainable. Google's [SRE workbook chapter](https://sre.google/workbook/alerting-on-slos/) is the right reference.
3. **Exemplar links** from latency metrics to traces. When you see a slow p99 spike you can click straight through to one of the actual traces that contributed.
4. **k8s_kube-state-metrics + node-exporter** at the cluster level, not per app. Almost always already there if you're using `kube-prometheus-stack`.

## What I deliberately did NOT do

- Per-pod sidecar log shippers. Centralised DaemonSet is cheaper and easier to maintain.
- Putting app config like log level in env vars hard-coded into the Deployment. That's what ConfigMap + a config-reload sidecar (or app-level SIGHUP) is for.
- Alerting on resource usage (CPU/memory %). If pods are OOMKilled or evicted, the existing restart/availability alerts will fire. Resource alerts mostly produce noise.
