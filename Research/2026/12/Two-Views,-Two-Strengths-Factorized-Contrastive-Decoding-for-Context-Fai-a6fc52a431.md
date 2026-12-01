---
title: "Two Views, Two Strengths: Factorized Contrastive Decoding for Context-Faithful Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38311"
tags: ["对比解码", "上下文忠实", "FCD"]
---

# Two Views, Two Strengths: Factorized Contrastive Decoding for Context-Faithful Large Language Models

提出因子化对比解码FCD，分别对比指令与段落两个视图，反事实段落上比采样提升7.2分。

[阅读原文](https://arxiv.org/abs/2611.38311)

## 内容

arXiv:2611.38311v1 Announce Type: new
Abstract: Large language models often return a memorized fact although the passage in their prompt updates or contradicts it. Contrastive decoding counters this by amplifying the difference between predictions under the full prompt and under a modified view of it. However, existing methods mainly tune the strength of this difference and share one view, the question alone, which removes the passage and also changes the directive that refers to it. Replacing one at a time, we find that the passage moves predictions many times more than the directive, which acts mainly where the passage contradicts the memorized fact. Based on these findings, we propose factorized contrastive decoding (FCD), which contrasts the full prompt with two views, one replacing only the directive and one replacing only the passage, each with its own strength. On six models and five passage benchmarks, FCD gains 7.2 points over sampling on counterfactual passages without compromising accuracy on ordinary ones, and its average over the two is the highest of all compared methods. Beyond passages, a matched view also helps when an instruction conflicts with a memorized quote. These results suggest that the directive and the passage are better contrasted separately than together. Code is available at https://github.com/js-lee-AI/FCD.
