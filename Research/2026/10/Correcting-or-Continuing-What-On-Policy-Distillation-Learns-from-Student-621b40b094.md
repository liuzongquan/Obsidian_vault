---
title: "Correcting or Continuing? What On-Policy Distillation Learns from Student Errors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18011"
tags: ["在线策略蒸馏", "学生错误", "数学推理"]
---

# Correcting or Continuing? What On-Policy Distillation Learns from Student Errors

发现在学生失败问题上做在线策略蒸馏不提升精度，8个配置均下降，p=0.0078。

[阅读原文](https://arxiv.org/abs/2610.18011)

## 内容

arXiv:2610.18011v1 Announce Type: cross
Abstract: On-policy distillation (OPD) trains a student on its own rollouts under a frozen teacher, mitigating the distribution mismatch of off-policy supervision. While prior work has primarily trained on problems a student can largely solve, we ask whether OPD can improve a student when training is restricted to problems it currently fails. We evaluate five representative OPD mechanisms with Qwen-3 and Phi-4 models under a unified competition-mathematics protocol. We find that OPD does not improve accuracy on this hard subset, with most mechanisms instead degrading performance despite continued decreases in training KL divergence. All eight configurations show a decline, and the two-sided sign test gives p=0.0078. In contrast, the same pipeline improves accuracy by 4.6 percentage points when training is not concentrated on failures, showing that the failure is conditional on the training regime rather than systematic. These findings suggest that OPD is effective when supervision is dominated by correct student prefixes, but can reinforce existing errors when training is concentrated on problems the student currently fails.
