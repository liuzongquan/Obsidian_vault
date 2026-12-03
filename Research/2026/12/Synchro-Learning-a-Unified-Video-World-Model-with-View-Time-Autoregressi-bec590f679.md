---
title: "Synchro: Learning a Unified Video World Model with View-Time Autoregression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04228"
tags: ["Synchro", "视频世界模型", "视图-时间自回归"]
---

# Synchro: Learning a Unified Video World Model with View-Time Autoregression

提出Synchro用视图-时间自回归统一单/多玩家世界探索，并支持实时多视图生成。

[阅读原文](https://arxiv.org/abs/2612.04228)

## 内容

arXiv:2612.04228v1 Announce Type: cross
Abstract: Single-player, multi-player, and source-video-based world exploration share a common challenge in modeling and managing observation context across views and time. We introduce Synchro, a video world model that unifies these settings through view-time autoregression. Synchro generates one video chunk of any view at a time, conditioned on a shared memory of all given and generated observations. This formulation facilitates joint learning of single- and multi-view generation, using shared context to maintain long-term consistency and cross-view synchronization. To support open-domain learning, we construct SyncOpenVid by re-rendering real-world videos into synchronized multi-view groups. We further introduce sparse view-time attention for efficient memory retrieval and marginal distribution matching distillation, which enables learning a many-view student from a two-view teacher. Together, these allow Synchro to generate up to four views in real time from open-domain images or videos over long rollouts, with only a 1.3B backbone. The same model also supports applications such as sparse-view and panorama-based exploration, joint first- and third-person generation, and out-of-sight dynamics. Synchro matches or outperforms recent models in memory consistency, cross-view synchronization, and camera control. Strong length extrapolation also emerges, as Synchro sustains consistent 60-second single-view rollouts despite training on clips of up to 20 seconds.
