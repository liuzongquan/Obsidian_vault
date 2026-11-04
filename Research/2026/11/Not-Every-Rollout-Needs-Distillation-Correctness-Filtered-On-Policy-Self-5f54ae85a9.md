---
title: "Not Every Rollout Needs Distillation: Correctness-Filtered On-Policy Self-Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.25842"
tags: ["C-OPSD", "自蒸馏", "AIME25"]
---

# Not Every Rollout Needs Distillation: Correctness-Filtered On-Policy Self-Distillation

测量发现错误回答梯度共享度更高，据此只蒸馏部分错误轨迹，训练时间减少约40%且性能持平。

[阅读原文](https://arxiv.org/abs/2610.25842)

## 内容

arXiv:2610.25842v2 Announce Type: replace
Abstract: On-policy self-distillation (OPSD) supervises student-generated trajectories with a reference-conditioned version of the same base model. We ask whether every trajectory supplies distinct supervision that warrants its distillation cost. Gradient measurements on Qwen3-1.7B at initialization reveal that correct and incorrect responses have similar individual gradient magnitudes, but incorrect responses have approximately three times the coherent gradient share. Their estimated population-mean directions also largely overlap. A signal--noise model fitted at a small group size tracks alignment at larger group sizes without refitting. Motivated by these measurements, we introduce correctness-filtered OPSD (C-OPSD), which generates one response per problem and distills only a subset of incorrect responses. Removing unselected rows before both distillation forwards avoids their teacher/student forward and student backward work. Across Qwen3-1.7B, 4B, and 8B on AIME24, AIME25, and HMMT25, C-OPSD achieves on-par performance with full OPSD. In a measured micro-batch-size-four implementation, executed rows decrease by approximately 68%, and with retained rows packed into full micro-batches, training takes about 40% less time while rollout generation remains unchanged. Together, the measurements and training results connect outcome-conditioned supervision redundancy to more compute-efficient distillation.
