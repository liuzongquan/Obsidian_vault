---
title: "VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37268"
tags: ["VimRobo", "具身记忆", "场景关系重建"]
---

# VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction

提出VimRobo在线上下文场景关系重建与多视角记忆检索，并构建RoboMemBench。

[阅读原文](https://arxiv.org/abs/2611.37268)

## 内容

arXiv:2611.37268v2 Announce Type: replace
Abstract: Reasoning over long-horizon embodied experience requires models to understand how visual evidence relates to motion, location, and time. However, existing methods reconstruct scenes or build explicit scene graphs offline, providing limited flexibility for organizing task-relevant evidence across instances within the model's context. We introduce VimRobo for online, in-context reconstruction of task-relevant scene relations. Our pilot study examines how memory representations and retrieval perspectives influence evidence localization and end-to-end accuracy. Building on these findings, we propose visual and motion memory from embodied experience and design multi-perspective memory retrieval to distinguish semantically similar observations using spatial or temporal task anchors. We further introduce in-context scene relation reconstruction, using task-specific skills to organize and visually verify retrieved evidence within this memory, shaping the agent's context for reasoning about scene relations. For training and evaluation, we develop a Q&A synthesis pipeline and construct RoboMemBench to assess cross-instance reasoning. Experiments on various embodied memory benchmarks demonstrate gains over baselines in descriptive, spatial, and temporal reasoning. Our project is available at https://atomrecur.github.io/VimRobo.
