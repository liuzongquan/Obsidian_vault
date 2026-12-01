---
title: "Short--Long Memory Cooperation for Streaming Scene Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38765"
tags: ["MemRAE", "流式重建", "长短记忆"]
---

# Short--Long Memory Cooperation for Streaming Scene Reconstruction

提出长短时场景记忆协作架构，将历史检索移出渲染路径，在最长达416帧轨迹上取得更优重建-延迟折中。

[阅读原文](https://arxiv.org/abs/2611.38765)

## 内容

arXiv:2611.38765v1 Announce Type: new
Abstract: An embodied agent must render earlier scene regions after they have left its recent observations, without making every novel-view query process an expanding history. A compact working representation supports economical rendering but must continually integrate incoming views without overwriting distant structure. We present \method{}, a biologically inspired architecture built on cooperating short- and long-term scene memory. A fixed-capacity working latent remains directly renderable, while a bounded patch bank stores historical evidence alongside its source camera geometry. Pre-update rendering residuals guide patch admission, and recalled patches join recent observations at block boundaries to update the working latent. Queries decode that latent alone, moving historical retrieval and reintegration entirely out of the rendering path. Across unified 6-layer and parameter-count-matched 16-layer benchmarks spanning up to $416$-frame trajectories, MemRAE establishes a favorable reconstruction--latency--memory Pareto frontier, transfers to DL3DV up to $T=256$ without DL3DV long-horizon retraining, and provides a compact working representation that also supports diffusion-based generative decoding.
