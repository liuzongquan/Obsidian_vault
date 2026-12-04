---
title: "Constrained Search Spaces for Cost-Efficient Video Understanding Harnesses"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05546"
tags: ["SPACE", "视频理解", "技能图"]
---

# Constrained Search Spaces for Cost-Efficient Video Understanding Harnesses

提出VideoHarness-SPACE在冻结VLM周围搜索可执行技能图，固定视觉预算下提升视频理解。

[阅读原文](https://arxiv.org/abs/2612.05546)

## 内容

arXiv:2612.05546v1 Announce Type: new
Abstract: Under a fixed visual budget, video harnesses have to decide what to observe, retain, and revisit. We introduce VideoHarness-SPACE, a search space of executable skill graphs around a frozen vision-language model (VLM). Human-specified skill implementations, input categories, and resource limits define the space; a proposer edits graph connections, activation conditions, and skill parameters. Typed outputs support reuse, while static and runtime checks enforce budgets for every input. With Qwen3.6-27B and a visual budget equivalent to 64 standard-resolution frames, the selected harness achieves 76.14% on 15,072 questions across four benchmarks, exceeding Uniform-64 by 0.96 points at nearly unchanged estimated base model computation. The same graph improves Qwen3-VL-8B-Instruct over Uniform-64 by 1.52 points without further search. Constrained program search improves video understanding while enforcing fixed visual budgets, without updating model weights.
