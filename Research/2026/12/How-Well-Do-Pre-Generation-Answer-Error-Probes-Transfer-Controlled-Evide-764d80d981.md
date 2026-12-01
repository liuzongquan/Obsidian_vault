---
title: "How Well Do Pre-Generation Answer Error Probes Transfer? Controlled Evidence in Gemma-3"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39575"
tags: ["Gemma-3", "错误探针", "跨语料迁移"]
---

# How Well Do Pre-Generation Answer Error Probes Transfer? Controlled Evidence in Gemma-3

研究Gemma-3-4B解码前隐状态线性探针的跨语料迁移，单源探针在分布偏移下AUROC由0.624降至0.558。

[阅读原文](https://arxiv.org/abs/2611.39575)

## 内容

arXiv:2611.39575v1 Announce Type: new
Abstract: Can a linear probe on a language model's prompt-time hidden state predict which upcoming answers will be wrong on an unseen corpus? We evaluate frozen Gemma-3-4B-IT representations immediately before decoding across nine medical QA corpora (5,848 binary items; 4,973 cross-corpus) and five MRQA extractive QA corpora (3,235 items; 2,750 cross-corpus). Single-source probes lose error-ranking discrimination under shift ($0.624 \to 0.558$ AUROC medical; $0.759 \to 0.709$ MRQA). With multi-source leave-one-corpus-out training, retaining 250 dense features raises AUROC over all 2,560 coordinates from 0.627 to 0.689 on medical QA (cross-source stability F) and from 0.763 to 0.807 on MRQA (pooled F), exceeding sparse autoencoder latents and lexical baselines. Dimension-matched random masks (0.677 medical, 0.788 MRQA), directional-sign checks, and zero-penalty optimizer controls reveal that capacity reduction and optimization regularization drive most gains, while risk extrapolation adds no AUROC benefit over matched $\beta = 0$. Disjoint covariance alignment helps medical pooled selection (+0.035 AUROC, -0.013 AP) but hurts MRQA, and cross-task transfer averages near chance (0.500, 0.489).
