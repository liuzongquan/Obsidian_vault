---
title: "What Survives Distillation? A Mechanistic Interpretability Study of GPT-2 and DistilGPT-2"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37157"
tags: ["知识蒸馏", "机制可解释性", "DistilGPT-2"]
---

# What Survives Distillation? A Mechanistic Interpretability Study of GPT-2 and DistilGPT-2

用CKA、logit lens与激活修补比较GPT-2与DistilGPT-2，发现IOI电路完全崩塌而Greater-Than电路经重映射保留。

[阅读原文](https://arxiv.org/abs/2610.37157)

## 内容

arXiv:2610.37157v1 Announce Type: new
Abstract: Knowledge distillation compresses large language models into compact students that preserve aggregate metrics, yet the mechanistic consequences of depth-reduction distillation remain largely uncharacterized. This work applies linear CKA, logit lens analysis, attention pattern decomposition, sparse autoencoder feature statistics, and activation patching to compare GPT-2 and its six-layer student DistilGPT-2 across two canonical circuits: the Indirect Object Identification (IOI) circuit and the Greater-Than (GT) circuit. The results reveal a compression-collapse dichotomy: the IOI circuit suffers complete mechanistic collapse (DistilGPT-2: 35.2% accuracy vs. 94.8%, zero name-mover preservation), while the GT circuit survives with 87.7% task performance recovery through active remapping of the teacher's layer-9 comparison head into student layer~4 (mean Pearson r = 0.945). These findings demonstrate that circuit compressibility governs mechanistic survival under distillation, and that aggregate metrics are insufficient diagnostics for circuit integrity.
