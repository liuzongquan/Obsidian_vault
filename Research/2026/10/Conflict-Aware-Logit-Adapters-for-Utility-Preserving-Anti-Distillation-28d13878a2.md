---
title: "Conflict-Aware Logit Adapters for Utility-Preserving Anti-Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31046"
tags: ["CALA", "反蒸馏", "对数适配器"]
---

# Conflict-Aware Logit Adapters for Utility-Preserving Anti-Distillation

CALA在冻结教师模型上加轻量残差适配器并冲突感知优化，降低学生模仿同时保持生成质量。

[阅读原文](https://arxiv.org/abs/2610.31046)

## 内容

arXiv:2610.31046v1 Announce Type: new
Abstract: While reasoning traces improve model capability, they also provide supervision signals for downstream distillation. Initial efforts to mitigate this issue rely on decoding-time interventions, but they incur high inference overhead and can harm the teacher model's natural fluency. We propose Conflict-Aware Logit Adapters (CALA), a lightweight training-time defense. CALA attaches a small residual adapter to a frozen teacher model and trains only the adapter. A proxy student identifies positions where imitation is most sensitive, and the adapter perturbs the output distribution at these positions while remaining within high-probability regions. A conflict-aware optimization strategy balances anti-distillation and utility objectives, while regularization preserves the teacher's performance and fluency. At inference time, CALA incurs modest overhead and requires no auxiliary model. Experiments on reasoning benchmarks show that CALA substantially reduces successful student imitation while maintaining near-original teacher performance and generation quality. These results establish CALA as a practical and efficient alternative to decoding-time approaches.
