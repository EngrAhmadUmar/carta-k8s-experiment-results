# CARTA Kubernetes Experiment Results

Published raw and derived results for the multi-node k3s experiments in the MSc dissertation:

**Optimizing Kubernetes Ingress and Load Balancing for Scientific Visualization: A Case Study on CARTA**

## Related repositories

| Artifact | Repository |
|----------|------------|
| Cluster deployment | [carta-experimental-setup-infrastructure](https://github.com/EngrAhmadUmar/carta-experimental-setup-infrastructure) |
| Workload generator | [carta-k8s-experiment-workload](https://github.com/EngrAhmadUmar/carta-k8s-experiment-workload) |
| **This dataset** | `carta-k8s-experiment-results` |

## Layout

```
manifest/          Selection manifest + summary CSVs used in the dissertation
raw/               Selected JSON replicates (include=yes in manifest)
  experiment-1/    Ingress comparison (NGINX vs Traefik)
  experiment-2/    Resource profile grid search
  experiment-3/    Scalability ladder (5–30 users)
  experiment-4/    Failure recovery (Ingress / backend / controller)
  baseline/        Connection-storm baseline (§6.1)
derived/
  tables/          Aggregated summary CSVs for paper tables
  figures/         Figure sources used in finalpaper.tex
```

## Which files were used in the paper?

See `manifest/final-results-manifest.csv`. Rows with `include=yes` are the dissertation-selected replicates. Superseded runs are excluded from `raw/` but documented in the manifest for traceability.

## Key published values (multi-node, n=3)

| Experiment | Headline finding |
|------------|------------------|
| Baseline | 25.3 s mean session establishment; 28.2:1 vs file open |
| Exp 1 failover | Traefik ingress downtime **12.2 s** vs NGINX **252.3 s** |
| Exp 2 | Moderate profile (200m/600m) selected; see `final-exp2-resource-summary.csv` |
| Exp 3 | 73.3% admission at 30 requested users; ~100% action success when admitted |
| Exp 4 | 100% session continuity across all nine failure-injection replicates |

Full aggregates: `manifest/final-exp1-aggregate-summary.csv`, etc.

## Reproduce or compare

1. Deploy testbed (infrastructure repo)
2. Run experiments (workload repo)
3. Compare your `multi-node-results/` JSON against files in `raw/` using the same metrics fields (`performance.successRate`, `resilience.ingressDowntime`, etc.)

## Version

Tag **`v1.0-dissertation`** corresponds to the May 2026 dissertation submission.
