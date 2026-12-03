---
title: "Echo-Forcing: Lifecycle-Aware KV Memory Management for Interactive Autoregressive Long-Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.16003"
tags: ["Echo-Forcing", "KV记忆", "长视频生成"]
---

# Echo-Forcing: Lifecycle-Aware KV Memory Management for Interactive Autoregressive Long-Video Generation

提出免训练Echo-Forcing框架，通过分层时间记忆、场景召回帧和差异感知记忆衰减实现更新-检索-衰减生命周期，提升交互式长视频生成质量与可控性。

[阅读原文](https://arxiv.org/abs/2605.16003)

## 内容

arXiv:2605.16003v2 Announce Type: replace
Abstract: Autoregressive video diffusion models enable open-ended generation through local attention and KV caching. However, existing training-free long-video methods primarily target stable extension under a single prompt, leaving prompt switching, historical scene recall, and old-scene forgetting largely unaddressed. We argue that the key challenge is not video length alone, but lifecycle-aware KV memory management: a flat cache cannot distinguish memories that should be updated during ongoing generation, retrieved at scene transitions, or decayed afterwards, causing stale-scene contamination, delayed responses to new prompts, and loss of long-range scene priors. To address this issue, we propose Echo-Forcing, a training-free framework that models interactive autoregressive video generation as KV memory evolution. It contains three coordinated mechanisms: (1)Hierarchical Temporal Memory, which organizes and updates stable anchors, compressed history, and recent windows under relative RoPE; (2)Scene Recall Frames, which construct compact spatially structured KV memories from historical scenes for transition-time retrieval; and (3)Difference-aware Memory Decay, which selectively attenuates conflicting old KV tokens according to old--new scene discrepancies. Together, these modules implement an update--retrieve--decay lifecycle under a bounded cache budget, supporting stable long-video generation, smooth transitions, hard cuts, and long-range scene recall. Extensive evaluations on VBench-Long and interactive generation settings demonstrate that Echo-Forcing achieves the strongest overall performance in both long-video quality and interactive controllability.Our code is released in https://github.com/mingqiangWu/Echo-Forcing.
