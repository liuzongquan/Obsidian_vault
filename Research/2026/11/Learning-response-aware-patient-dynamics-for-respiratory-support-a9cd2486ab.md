---
title: "Learning response-aware patient dynamics for respiratory support"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.32782"
tags: ["呼吸支持", "患者动力学", "ICU"]
---

# Learning response-aware patient dynamics for respiratory support

提出响应感知的患者动力学模型，将生理变化分解为基线动态与呼吸支持相关偏移，在两机构ICU队列上预测相当或更优。

[阅读原文](https://arxiv.org/abs/2609.32782)

## 内容

arXiv:2609.32782v4 Announce Type: replace
Abstract: Respiratory support can shape the short-term physiological trajectory of critically ill patients, but patients receiving the same intervention may follow different physiological trajectories. Clinical patient dynamics models typically predict future states from recent physiology and recorded interventions, while physiological change is mainly represented through the predicted future state. We propose a response-aware patient dynamics model that explicitly represents physiological change during autoregressive state updating. The model decomposes predicted physiological change into state-dependent baseline dynamics and respiratory-support-associated deviations, with room air providing a reference for the decomposition. We provide a formal analysis of this reference-anchored formulation. A response pathway encodes the predicted physiological change and uses it to update the latent patient state across the forecast horizon. Across ICU cohorts from two independent institutions, the proposed model achieves comparable overall trajectory prediction to patient dynamics baselines, with more consistent improvements when physiological states are changing.
