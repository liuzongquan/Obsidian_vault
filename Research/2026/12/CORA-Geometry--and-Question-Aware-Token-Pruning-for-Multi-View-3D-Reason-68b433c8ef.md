---
title: "CORA: Geometry- and Question-Aware Token Pruning for Multi-View 3D Reasoning in VLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39210"
tags: ["CORA", "Token剪枝", "多视图3D问答"]
---

# CORA: Geometry- and Question-Aware Token Pruning for Multi-View 3D Reasoning in VLMs

提出免训练CORA在视觉编码器、语言模型前及后层协调剪枝，在48个设置中43个最优，并保持95.7%全Token性能。

[阅读原文](https://arxiv.org/abs/2611.39210)

## 内容

arXiv:2611.39210v1 Announce Type: new
Abstract: Multi-view 3D question answering requires vision-language models (VLMs) to process thousands of visual tokens from overlapping views. Pruning before joint question-scene processing can discard necessary evidence, while postponing selection increases the cost of early language-model layers. We find that question-to-visual attention provides weak object localization in early layers and becomes more informative in later layers. This motivates CORA, a training-free framework that coordinates compression at three complementary locations: within the vision encoder, before the language model, and within its later layers. First, depth and camera poses identify repeated surface observations, allowing pruning within the vision encoder. The resulting savings fund a larger early language-model context that preserves diverse scene evidence. Second, spatial coverage and representative selection populate this context with tokens capturing distinct scene regions and visual features. Third, after question-scene interaction, attention selects the evidence retained for later layers. The first two stages depend only on the scene and can be reused across questions. Across four VLM backbones and three 3D benchmarks, CORA achieves the highest score in 43 of 48 settings. At reference budgets of 4-4.5\%, it retains 95.7\% of full-token performance at matched encoder-plus-prefill FLOPs, compared with 87.6\% for the strongest baseline. CORA also achieves a $3.58\times$ time-to-first-token speedup under scene reuse and transfers to video question answering.
