# k8s-production-patterns

A pattern library for running real workloads on Kubernetes. Each manifest is annotated with the *why*, not just the YAML.

> Companion to [`aks-terraform-module`](https://github.com/shohrabniaz/aks-terraform-module). That repo gets you a cluster. This one gets you workloads worth running on it.

## What's in here

| File | What it shows |
|---|---|
| [`01-namespace-with-quotas.yaml`](manifests/01-namespace-with-quotas.yaml) | Pod Security Admission `restricted`, ResourceQuota, LimitRange |
| [`02-deployment-with-probes.yaml`](manifests/02-deployment-with-probes.yaml) | Three probe types, preStop drain, topology spread, locked-down securityContext |
| [`03-hpa.yaml`](manifests/03-hpa.yaml) | HPAv2 with CPU + custom RPS metric, asymmetric scale-up/scale-down |
| [`04-pdb.yaml`](manifests/04-pdb.yaml) | PodDisruptionBudget tuned for upgrades and autoscaler |
| [`05-network-policy.yaml`](manifests/05-network-policy.yaml) | Default-deny + named allow policies, IMDS blocked on egress |
| [`06-service-monitor.yaml`](manifests/06-service-monitor.yaml) | Prometheus Operator scrape config + SLO `PrometheusRule` alerts |
| [`07-external-secrets.yaml`](manifests/07-external-secrets.yaml) | External Secrets Operator → Azure Key Vault via Workload Identity |
| [`helm-chart/webapp/`](helm-chart/webapp/) | Same patterns, packaged as a parameterised Helm chart |

## Two docs worth reading

- [`docs/observability.md`](docs/observability.md) — what's wired up, what isn't, why
- [`docs/security-baseline.md`](docs/security-baseline.md) — every security control, what it costs you, what it buys you

## Try it

The manifests assume a cluster with:
- Prometheus Operator (`kube-prometheus-stack`)
- External Secrets Operator (`external-secrets`)
- An Ingress controller in namespace `ingress-nginx`

```bash
kubectl apply -f manifests/01-namespace-with-quotas.yaml
kubectl apply -f manifests/
kubectl -n webapp get pods,svc,hpa,pdb,networkpolicy,servicemonitor,prometheusrule,externalsecret
```

For the Helm chart:

```bash
helm install webapp helm-chart/webapp/ -n webapp --create-namespace \
  --set image.tag=1.0.0
```

## Philosophy

Every pattern here was learned from an outage. Examples:

- The `preStop: sleep 15` looks weird until you've debugged "why does my LB return 502 during deploys"
- The custom HPA scale-down stabilisation window (`300s`) exists because thrashing replicas after a traffic spike caused a downstream stampede
- Liveness probe NOT depending on the database is the difference between "outage in one service" and "outage everywhere"

If something here looks weird, the comment above it explains why. If the explanation is unconvincing, push back — I'm happy to argue.

## License

MIT
