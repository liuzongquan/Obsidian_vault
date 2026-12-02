---
title: "Used Is Not READ: Testing LiDAR and Radar Grounding in Driving VLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01612"
tags: ["驾驶VLM", "LiDAR接地", "READ基准"]
---

# Used Is Not READ: Testing LiDAR and Radar Grounding in Driving VLMs

提出READ与Unboxed基准，测试驾驶VLM是否真正读取激光雷达与雷达测量而非仅依赖输入。

[阅读原文](https://arxiv.org/abs/2612.01612)

## 内容

arXiv:2612.01612v1 Announce Type: new
Abstract: When poor lighting or blur hides camera detail, LiDAR and radar can still give driving vision-language models (VLMs) distance and motion measurements. Their benefit depends on how accurately the model reports them, but altering or removing an input shows only that it is used, not that it is read. We ask whether VLMs report these measurements accurately and how representation, training, and degraded or missing inputs affect their reporting. We introduce READ (Replace, Erase, Anchor, Degrade), which replaces, removes, and degrades inputs and compares answers with rule-based and trained reference readers given the same evidence. READ evaluates task accuracy, measurement reporting, sensor dependence, and robustness together, exposing failures that accuracy alone can miss. We also introduce Unboxed, a benchmark asking whether LiDAR-observed road regions contain obstacles missing from the supplied detections. We give a VLM the same top-down grid of laser-beam returns as learned vectors, an image, or text. Its answers use this grid but only partly read it. Under simulated camera darkening and blur, a grid-as-text model reaches 69.1% balanced accuracy, 14.1 points above a baseline without the grid but below a reference reader given the queried region (94.0%). Replacing the grid with another scene's lowers its accuracy by 17.2 points, yet answers follow the replacement at a balanced rate of only 63%. Reconstruction training can lower the accuracy of learned vectors. Fogging cameras and LiDAR lowers grid-text accuracy to 51.7% and degrades even the reference readers. For learned vectors, removing cameras costs more than replacing them, overstating dependence on camera content. Learned object vectors report motion direction more reliably than velocity, while a larger VLM given the target object reports distance and motion.
