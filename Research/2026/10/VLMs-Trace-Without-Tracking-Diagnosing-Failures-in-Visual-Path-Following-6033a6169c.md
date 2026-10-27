---
title: "VLMs Trace Without Tracking: Diagnosing Failures in Visual Path Following"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.15672"
tags: ["视觉路径跟随", "VLM追踪", "路径保持"]
---

# VLMs Trace Without Tracking: Diagnosing Failures in Visual Path Following

系统测试VLM连续视觉路径跟随能力，发现前沿模型在邻近路径干扰下追踪脆弱，且缩放与推理难修复。

[阅读原文](https://arxiv.org/abs/2605.15672)

## 内容

arXiv:2605.15672v2 Announce Type: replace-cross
Abstract: Vision-language models (VLMs) perform strongly on multimodal benchmarks, yet their ability to reliably follow continuous visual structure remains unclear. We focus on path following, a basic operation that requires following a selected path through successive visual continuations. Before considering complex factors such as crossings or overlaps, we first test whether current VLMs can robustly follow a simple continuous line under controlled settings that remove such confounds. Across frontier models, we find that tracing is already fragile, with this vulnerability manifesting as unstable path preservation in the presence of other nearby paths. Analysis of internal representations shows that information needed to determine the correct path continuation becomes weaker, with this degradation already emerging in the visual encoding stage. Common remedies do not resolve this weakness: model scaling provides limited improvement, additional reasoning provides uneven gains at substantial cost, and explicit tracing instructions fail to stabilize performance. The same path-preservation failures and sensitivity to nearby paths persist in visually richer and more realistic settings, suggesting that current VLMs lack a robust mechanism for following a selected path.
