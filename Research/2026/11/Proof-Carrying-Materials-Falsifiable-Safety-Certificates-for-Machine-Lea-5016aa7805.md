---
title: "Proof-Carrying Materials: Falsifiable Safety Certificates for Machine-Learned Interatomic Potentials"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.12183"
tags: ["PCM", "原子间势", "Lean认证"]
---

# Proof-Carrying Materials: Falsifiable Safety Certificates for Machine-Learned Interatomic Potentials

Proof-Carrying Materials用对抗证伪、bootstrap包络和Lean 4认证审计MLIP，单模型筛稳定材料漏检93%，审计后热电筛选多发现62种。

[阅读原文](https://arxiv.org/abs/2603.12183)

## 内容

arXiv:2603.12183v3 Announce Type: replace-cross
Abstract: Machine-learned interatomic potentials (MLIPs) are deployed for high-throughput materials screening without formal reliability guarantees. We show that a single MLIP used as a stability filter misses 93% of density functional theory (DFT)-stable materials (recall 0.07) on a 25,000-material benchmark. Proof-Carrying Materials (PCM) closes this gap through three stages: adversarial falsification across compositional space, bootstrap envelope refinement with 95% confidence intervals, and Lean 4 formal certification. Auditing CHGNet, TensorNet and MACE reveals architecture-specific blind spots with near-zero pairwise error correlations (r <= 0.13; n = 5,000), confirmed by independent Quantum ESPRESSO validation (20/20 converged; median DFT/CHGNet force ratio 12x). A risk model trained on PCM-discovered features predicts failures on unseen materials (AUC-ROC = 0.938 +/- 0.004) and transfers across architectures (cross-MLIP AUC-ROC ~ 0.70; feature importance r = 0.877). In a thermoelectric screening case study, PCM-audited protocols discover 62 additional stable materials missed by single-MLIP screening - a 25% improvement in discovery yield.
