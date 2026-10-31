---
title: "Inside VLM Chart Reading: Tracing Value Reading from Vertical Bar Charts Across Space and Depth"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.13745"
tags: ["图表理解", "激活修补", "Qwen2.5-VL"]
---

# Inside VLM Chart Reading: Tracing Value Reading from Vertical Bar Charts Across Space and Depth

用反事实激活修补研究视觉语言模型读柱状图数值的内部表征，发现几何与刻度状态可来自不同供体并组合。

[阅读原文](https://arxiv.org/abs/2609.13745)

## 内容

arXiv:2609.13745v2 Announce Type: replace
Abstract: Vision-language models (VLMs) can answer chart questions accurately, but output accuracy alone provides limited insight into the internal representations supporting exact value reading. We study value reading from vertical bar charts through controlled counterfactual activation patching in Qwen2.5-VL-7B-Instruct and InternVL3.5-8B. Our study connects three analyses. First, under one-tick bar-height counterfactuals, patching states selected by the changed-height region produces greater restoration of the original answer preference than patching states selected by the invariant bar body. Across language-model depth, restoration from legend- and series-related positions declines earlier than restoration from bar-geometry and axis-scale positions. Second, we identify middle-layer states at series-related prompt positions that can restore answer preference under legend swaps. Resetting these states selectively weakens restoration from an earlier visual-legend patch, demonstrating their causal role in the downstream effects of that intervention. Third, a factorial analysis shows that both models can combine geometry and scale states from separate donors to favor the combined target answer. Together, these results provide causal evidence about the internal states supporting exact bar-value reading.
