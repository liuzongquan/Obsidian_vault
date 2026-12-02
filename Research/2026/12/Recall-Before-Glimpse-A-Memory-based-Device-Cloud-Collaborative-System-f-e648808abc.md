---
title: "Recall Before Glimpse: A Memory-based Device-Cloud Collaborative System for Online Video Understanding on Mobile Devices"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01295"
tags: ["Muse", "端云协同", "视频理解"]
---

# Recall Before Glimpse: A Memory-based Device-Cloud Collaborative System for Online Video Understanding on Mobile Devices

提出基于云端记忆的端云协同系统Muse，端到端延迟加速1.42-1.86倍，准确率提升2.01%-6.20%。

[阅读原文](https://arxiv.org/abs/2612.01295)

## 内容

arXiv:2612.01295v1 Announce Type: cross
Abstract: Video Large Language Models (VideoLLMs) have demonstrated strong capabilities in online video understanding tasks and are increasingly deployed in mobile web applications. Existing edge-cloud collaborative systems select and upload query-relevant frames to cloud servers instead of transmitting the entire video stream upon query arrival. However, when deployed on mobile devices, these systems suffer severe performance degradation because they indiscriminately upload selected frames for every query over constrained uplink bandwidth. To address this challenge, this paper proposes Muse, a memory-based device-cloud collaborative system for efficient online video understanding. Muse continuously maintains a compact cloud memory of query-irrelevant visual tokens. For each query, Muse first attempts to generate a response from the cloud memory and only selects and uploads additional frames from the mobile device when necessary. To realize this design, Muse introduces a memory-conditioned entropy-based routing mechanism to balance accuracy and end-to-end latency and a memory-guided online Determinantal Point Process (DPP)-based frame selection mechanism to improve accuracy within a limited system cost. Our evaluation shows that Muse achieves a 1.42-1.86x speedup in end-to-end latency and a 2.01%-6.20% accuracy improvement over state-of-the-art edge-cloud collaborative baselines.
