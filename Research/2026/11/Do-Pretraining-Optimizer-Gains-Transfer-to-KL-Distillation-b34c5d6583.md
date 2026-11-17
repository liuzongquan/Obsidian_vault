---
title: "Do Pretraining Optimizer Gains Transfer to KL Distillation?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19419"
tags: ["KL蒸馏", "优化器", "Muon"]
---

# Do Pretraining Optimizer Gains Transfer to KL Distillation?

对比AdamW、AdaGrad与矩阵优化器在KL蒸馏中的表现，发现预训练优化器收益并不能自动迁移。

[阅读原文](https://arxiv.org/abs/2611.19419)

## 内容

arXiv:2611.19419v1 Announce Type: cross
Abstract: Matrix-structured optimizers can improve language-model pretraining, but it is unclear whether these gains transfer to short-horizon KL distillation from an instruction-tuned initialization. We compare AdamW and diagonal AdaGrad with two tractable Shampoo reductions, SOAP, and All-2D Muon across four dense Qwen student-teacher pairs under a common forward-KL objective and fixed training budget. Across scales, none of the evaluated matrix-structured recipes consistently improves the quality versus trainer-time trade-off over the elementwise references: AdamW generally attains the lowest validation KL, while AdaGrad can be slightly faster at larger scale. SOAP often tracks AdamW in KL but incurs substantial trainer-time overhead, and the two Shampoo reductions reverse ordering across model pairs, showing that conclusions depend on the feasible recipe. These results suggest that pretraining optimizer gains do not transfer automatically to KL distillation and should be re-established for the target objective and systems regime.
