---
title: "Tracking Any Point with Agentic Visual Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34943"
tags: ["AgenTAP", "点跟踪", "VLM智能体"]
---

# Tracking Any Point with Agentic Visual Reasoning

提出基于VLM智能体的点跟踪方法AgenTAP，直接预测点坐标与可见性。

[阅读原文](https://arxiv.org/abs/2611.34943)

## 内容

arXiv:2611.34943v1 Announce Type: new
Abstract: A general-purpose Vision-Language Model (VLM) has surpassed expert vision models in many domains such as object detection and video recognition. However, point correspondence is known to be challenging for VLMs since it goes beyond object-level recognition: it requires pixel-level localization of the same physical surface point across observations, even when appearance changes or the point disappears and later reappears. In this paper, we introduce AgenTAP, a VLM-based agent that directly predicts point coordinates and visibility and actively reasons over videos. Starting from its own estimate, the agent autonomously chooses what to inspect and uses the resulting evidence to verify point identity and refine its predictions. With GPT-6 Astra, it surpasses expert vision models in both point localization and visibility prediction, without correspondence-specific fine-tuning. We further use AgenTAP to re-identify physical points after disappearance and reconnect fragmented tracks, constructing EgoTAP-4D, a dataset of 3D point trajectories in long real-world egocentric videos. On sampled reappearing points, its predictions approach human agreement, and adding EgoTAP-4D to D4RT training improves average 3D tracking performance.
