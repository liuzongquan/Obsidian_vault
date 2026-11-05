---
title: "A Bag of Tricks for Defending Deep Learning-based Face Recognition Pipelines against Backdoor Attacks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06412"
tags: ["人脸识别", "后门防御", "数据投毒"]
---

# A Bag of Tricks for Defending Deep Learning-based Face Recognition Pipelines against Backdoor Attacks

提出三种针对人脸识别流水线的后门防御技巧，覆盖训练时检测与推理时过滤。

[阅读原文](https://arxiv.org/abs/2611.06412)

## 内容

arXiv:2611.06412v1 Announce Type: cross
Abstract: The protection of mature, multi-stage Face Recognition Systems is crucial to system providers. This technical report targets the threat model most relevant to industry practitioners: although model training is performed in-house, training data is sourced from possibly-compromised third parties. Given this setting, we present three practical defense "tricks" against data poisoning-based backdoor attacks. The first operates at training-time, detecting poisoned identities during training or prior to a pipeline's deployment. The last two operate at inference-time, filtering suspicious inputs before an answer can be sent back to a potential attacker. Each method is presented with their motivation, algorithms and computational impact, and evaluated on realistic face recognition workloads. Our goal is to provide actionable hardening techniques to system providers.
