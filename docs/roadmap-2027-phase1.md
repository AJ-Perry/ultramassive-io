# Roadmap 2027, Phase 1 status

Phase 1 of the Q1 to Q2 2027 roadmap ("Quick Wins and Guardrails") is built as four epics in the NOC SDK repository, `AJ-Perry/ultramassive-noc-lite`, and merged there on 27 Dec 2026. None of it is wired into these pages or deployed to the gateway fleet yet.

## Labels

Every result below is **SIMULATED SANDBOX**: tests and benchmarks ran on CI machines and a CPU with synthetic data. Nothing here is a **LIVE VERIFIED** fleet measurement. Fleet rollout items are **METADATA-ONLY** until deployed.

## Epics

| Epic | What it does | Sandbox result |
|---|---|---|
| The Harness (R14) | Ωgeo ∈ {0, ∞} geofence, UM-ECON-3 cap and the J.U.L.E.S. 1.00x EEOC breaker in one guard loop that calls no model, uses integer math only and fails closed | 19 of 19 tests; no invariant broken on 100,000 random requests |
| SConU (R11) | Conformal p-values escalate out-of-distribution requests to FRONTIER or HITL before a ledger commit | 8 of 8 tests; 5.0% escalated in distribution at α = 5% |
| Radioactivity (R13) | Sixth NOC Autologous Filter signal: tests a candidate checkpoint's output for the green-list watermark | 6 of 6 tests; 0 false trips on clean synthetic checkpoints |
| LayerCast (R3) | BF16 weight storage with FP32 compute per layer | 4 of 4 tests; weight bytes halved; output shift across split orders 7.1e-7 (BF16 compute: 3.2e-3) on a toy CPU model |

## Phase 1 gate

The gate (out-of-distribution fail-safe verified, safety loops pass 100%, fleet memory drops with throughput flat or up) has **not passed**. It needs a run on GPU hardware. Phase 2 does not start until it passes.

## Sources

- R3: Yuan et al., "Understanding and Mitigating Numerical Sources of Nondeterminism in LLM Inference", arXiv 2506.09501.
- R11: Wang et al., "SConU: Selective Conformal Uncertainty in Large Language Models", arXiv 2504.14154.
- R13: Sander, Fernandez, Durmus, Douze, Furon, "Watermarking Makes Language Models Radioactive", arXiv 2402.14904 (NeurIPS 2024).
- R14: Xu et al., "The Harness: One Agent Harness for Anything that Acts", December 2026.
