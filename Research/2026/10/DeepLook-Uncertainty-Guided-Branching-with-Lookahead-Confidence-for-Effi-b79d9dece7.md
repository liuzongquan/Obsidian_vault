---
title: "DeepLook: Uncertainty-Guided Branching with Lookahead Confidence for Efficient Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.22602"
tags: ["DeepLook", "测试时扩展", "置信度分支"]
---

# DeepLook: Uncertainty-Guided Branching with Lookahead Confidence for Efficient Reasoning

DeepLook只在不确定处分支并按前瞻平均置信度排序，多数设定准确率不降而token少87.3%。

[阅读原文](https://arxiv.org/abs/2607.22602)

## 内容

arXiv:2607.22602v2 Announce Type: replace
Abstract: Test-time scaling improves large language model reasoning, but spends compute uniformly along a reasoning trace, even in stretches that are already stable. Motivated by the observation that reasoning failures show an early onset of uncertainty, we introduce DeepLook, a training-free decoding framework that monitors segment-level confidence, branches only at uncertainty bottlenecks, and ranks candidate continuations by Average Lookahead Confidence (ALC)---their mean confidence over fixed-horizon rollouts---before completing and voting over a pruned subset. On four competition mathematics benchmarks across four open models, DeepLook matches or exceeds the accuracy of DeepConf-low in 12 of 16 settings while generating 87.3% fewer tokens, showing that a model's own confidence is informative enough to decide where extra decoding compute is worth spending. On knowledge-intensive GPQA-Diamond the accuracy advantage disappears even though the token saving does not: coherent hallucinations also receive high ALC, so internal confidence localizes instability, not falsehood. Code is available at https://github.com/txyang1/deeplook.
