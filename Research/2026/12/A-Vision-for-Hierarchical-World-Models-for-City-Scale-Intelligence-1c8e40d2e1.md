---
title: "A Vision for Hierarchical World Models for City-Scale Intelligence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00420"
tags: ["分层世界模型", "城市智能", "愿景论文"]
---

# A Vision for Hierarchical World Models for City-Scale Intelligence

提出分层世界模型愿景框架，把局部站点、城区与全市模型按时间尺度组织，共享预测表征支撑城市级决策。

[阅读原文](https://arxiv.org/abs/2612.00420)

## 内容

arXiv:2612.00420v1 Announce Type: new
Abstract: Cities are observed through vehicle cameras, roadside sensors, aerial platforms, and mobility records, yet these diverse sources rarely provide a unified view of how local events influence the wider urban system. World models offer a promising approach by learning predictive representations of an environment to support future decisions. However, extending them from individual vehicles or scenes to an entire city requires more than increasing model size: observations, interactions, and decisions must be coordinated across different spatial and temporal scales. We propose a vision of hierarchical world models (HWMs), a framework that organizes specialized world models across local sites, districts, and city-wide systems. Each model in the hierarchy follows an encode-predict-utilize process at its own temporal scale, sharing compact predictive representations with higher levels while receiving broader context and decision objectives from above. The framework addresses latent alignment, temporal coordination, and the feasibility of higher-level decisions through predictive rollouts. Using an illustrative example of two intersections, we argue why accurate local predictions alone may be insufficient for coordinated decisions across the urban network. We further discuss some open problems in the realization of hierarchical world models. This is a vision paper that establishes a structured foundation for multimodal urban state representation and hierarchical decision-making, providing a concrete research scope toward city-scale intelligence.
