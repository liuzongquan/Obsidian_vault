---
title: "Edit, Don't Imitate: Minimal-Edit On-Policy Distillation for Multimodal Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30231"
tags: ["最小编辑蒸馏", "多模态推理", "策略内蒸馏"]
---

# Edit, Don't Imitate: Minimal-Edit On-Policy Distillation for Multimodal Reasoning

提出最小编辑纠正式策略内蒸馏，教师仅惩罚不利token，使小模型在测试时无需图像描述即达到带描述的基线水平。

[阅读原文](https://arxiv.org/abs/2610.30231)

## 内容

arXiv:2610.30231v1 Announce Type: cross
Abstract: Visual mathematical reasoning can fail before reasoning begins: when a vision-language model (VLM) misreads a diagram, subsequent reasoning proceeds from false premises. This perceptual bottleneck is especially pronounced in smaller models, while accurate textual descriptions can substantially narrow the gap to larger models. Because obtaining such descriptions at inference requires additional annotation or model calls, we propose minimal-edit corrective on-policy distillation. Using reference figure descriptions and verified reference solutions as training-only information, a teacher scores incorrect student rollouts under a minimal-edit objective, and only teacher-disfavored tokens contribute to the corrective loss. Correct rollouts receive task-reward reinforcement learning. This preserves on-policy supervision while avoiding full-response imitation. Across model scales, the method requires no descriptions at test time and meets or exceeds the corresponding base model supplied with a reference figure description at inference. It also improves perception-oriented performance, particularly low-level geometric perception, and transfers to external mathematics and perception benchmarks. Because the minimal-edit teacher evaluates corrections rather than generating its own solution, the method remains effective with a frozen same-size teacher, although its gains are smaller than with a larger teacher on most metrics.
