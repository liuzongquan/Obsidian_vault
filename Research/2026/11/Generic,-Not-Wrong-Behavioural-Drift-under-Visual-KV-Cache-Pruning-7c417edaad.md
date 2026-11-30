---
title: "Generic, Not Wrong: Behavioural Drift under Visual KV-Cache Pruning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37419"
tags: ["KV缓存剪枝", "行为漂移", "Video-LLM"]
---

# Generic, Not Wrong: Behavioural Drift under Visual KV-Cache Pruning

发现Video-LLM视觉KV缓存剪枝虽保住准确率，但最高27%的预测改变，字幕R@1从33%降至15.4%。

[阅读原文](https://arxiv.org/abs/2611.37419)

## 内容

arXiv:2611.37419v1 Announce Type: cross
Abstract: Visual tokens dominate the KV cache of Video-LLMs, making their pruning a common efficiency strategy whose validity is typically established by showing that task accuracy is preserved. A flat accuracy curve does not imply preserved behaviour: across twelve pruning configurations on NExT-QA, up to 27% of predictions change while accuracy moves only marginally. Accuracy also fails to separate uniform-random selection from attention-based criteria, whereas a paired, label-free divergence measure against the model's own full-cache generation separates them with a clear margin. On MSR-VTT captioning, pruned captions become far less able to identify which video they describe (R@1 33.0% to 15.4%) and more generic in vocabulary, and truncating full-cache captions to the same length does not reproduce this loss. The reference-based metrics we report show no consistent degradation, tracking caption length instead of content. We recommend that pruning evaluations report a uniform-random control alongside any attention-based criterion, together with at least one paired, length-robust behavioural measure.
