---
title: "Explaining Basketball Shot Classifications with Grad-CAM: An Investigation of Shortcut Reliance with Spatiotemporal Correlations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33263"
tags: ["Grad-CAM", "篮球动作识别", "捷径依赖"]
---

# Explaining Basketball Shot Classifications with Grad-CAM: An Investigation of Shortcut Reliance with Spatiotemporal Correlations

用Grad-CAM与模糊干预分析R(2+1)D-18在Basketball-51上的显著区域，中心区域模糊使准确率从69.3%降至43.7%，提示模型依赖任务相关区域。

[阅读原文](https://arxiv.org/abs/2610.33263)

## 内容

arXiv:2610.33263v1 Announce Type: new
Abstract: Basketball action recognition is used in high-stakes scenarios to inform such tasks as specialized coaching, yet the evidence used by its deep-learning models is poorly understood. This paper investigates whether there is evidence that an R(2+1)D-18 model trained on the Basketball-51 dataset relies on spurious spatiotemporal correlations when classifying basketball shot outcomes. Gradient-weighted Class Activation Mapping (Grad-CAM) was used to generate spatiotemporal saliency maps, whose faithfulness was evaluated by progressively blurring the most salient pixels. Twenty saliency maps were then visually reviewed for recurring salient regions. Grad-CAM highlighted spatially central regions of clips including the shooter, net, and occasionally the courtside crowd. Blurring interventions were conducted to support these patterns. Blurring the central region resulted in an accuracy of 43.7%, compared to the original test accuracy of 69.3% and random-blurred accuracy of 50.9%. The additional 7.2 percentage-point reduction from central blurring compared to random blurring suggests that the model relies on task-relevant visual regions; this highlights the need for continual audits to ensure trustworthy, equitable sports analytics.
