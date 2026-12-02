---
title: "ContextRenderer: Dynamic-Context Video Generation for Interactive Game Worlds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25838"
tags: ["ContextRenderer", "交互游戏世界", "视频扩散"]
---

# ContextRenderer: Dynamic-Context Video Generation for Interactive Game Worlds

提出自回归视频扩散渲染器ContextRenderer，支持长时交互游戏画面生成。

[阅读原文](https://arxiv.org/abs/2611.25838)

## 内容

arXiv:2611.25838v2 Announce Type: replace
Abstract: Interactive game world models separate executable world evolution from visual generation, using video models as generative renderers to turn engine proxies into detailed observations. During sustained gameplay, however, existing renderers struggle to track evolving conditions without losing long-horizon continuity, and rarely generalize across diverse proxy formats and target styles. We therefore introduce ContextRenderer, an autoregressive video diffusion framework designed for both dynamic conditioning and cross-proxy generalization. It couples Dynamic-Context Learning (DCL) for chunk-level interaction supervision with Recurrent History Compression (RHC) to follow condition updates while preserving visual continuity within a bounded token budget. Across proxy representations, Cross-Representation Flow Alignment (CRFA) connects proxy reconstruction with appearance and interaction variation through a shared high-fidelity reconstruction. WorldPrism, our interaction-centric dataset constructed from agent-built worlds, AAA gameplay, and open-source videos, supplies the corresponding renderings and chunk-level annotations for these learning tasks. Experiments on GWM-Bench and Solar-Bench show improved reconstruction and visual quality, while qualitative results demonstrate minute-long interactive rendering under changing prompts and subject references.
