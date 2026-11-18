---
title: "Code World Model 2.0: Towards Infinite Controllable Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22925"
tags: ["Invoker-Render", "可控视频", "ProForcing"]
---

# Code World Model 2.0: Towards Infinite Controllable Video Generation

论文提出Invoker-Render与ProForcing，用双向创作模型和四步流式模型实现可控视频生成，支持30分钟稳定推演。

[阅读原文](https://arxiv.org/abs/2611.22925)

## 内容

arXiv:2611.22925v1 Announce Type: new
Abstract: Visual proxies decouple explicit world-state simulation from photorealistic video synthesis, offering a controllable interface for both offline clip creation and real-time interactive streaming. Yet a practical renderer must address two challenges. Upstream proxies vary from coarse layouts to fine articulated geometry depending on the interaction, and streaming inference must operate in a few causal steps without accumulating drift across self-generated history. We present Invoker-Render, pairing a bidirectional creation model with a causal four-step streaming model under a shared conditioning interface over structural proxies, an appearance reference, and language. Trained on an aligned approximately 200-hour multi-granularity corpus, Invoker-Render honors fine geometric constraints when supplied while synthesizing plausible local motion under coarse proxies, enabling runtime selection of input detail. To bridge bidirectional creation and real-time streaming without compounding step compression and rollout drift, we introduce Progressive Forcing (ProForcing). ProForcing first trains a causal predictor and distills it into a four-step renderer using histories derived from training videos. Training then shifts to continuous self-generated rollouts. A pipelined serving stack supports efficient streaming inference. Experiments show versatile control across proxy families, granularities, and camera paths, consistent gains over recent streaming baselines, and stable 30-minute racing rollouts that preserve scene and subject appearance.
