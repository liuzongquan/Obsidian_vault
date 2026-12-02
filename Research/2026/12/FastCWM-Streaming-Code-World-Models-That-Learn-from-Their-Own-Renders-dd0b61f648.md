---
title: "FastCWM: Streaming Code World Models That Learn from Their Own Renders"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01144"
tags: ["FastCWM", "代码世界模型", "流式渲染"]
---

# FastCWM: Streaming Code World Models That Learn from Their Own Renders

提出分块同步的代码世界模型FastCWM，编辑延迟降至3.73秒，任务成功率83.1%并支持渲染回环学习。

[阅读原文](https://arxiv.org/abs/2612.01144)

## 内容

arXiv:2612.01144v1 Announce Type: cross
Abstract: Code world models combine executable scene programs with video diffusion for physically structured simulation, yet existing pipelines compile full scripts before offline rendering. Consequently, mid-stream user edits take minutes and force full prefix recomputation, while open-loop execution prevents the code policy from learning from rendered frames. We introduce FastCWM, a chunk-synchronized code world model that allows users to steer a simulation in seconds without re-rendering prefix history and learns from its own rendered feedback. At each $17$-frame causal chunk, a code agent emits compact state-transition patches $\Delta c\_t$ over explicit $3$D proxies, while a $4$-step streaming renderer synthesizes matching video frames over a sliding key-value cache so edits branch immediately from cached memory. One-to-one chunk alignment further enables render-in-the-loop learning during offline training, where physical and visual verifiers localize errors to individual patches and resample suffixes from cached states before distilling repairs into single-pass inference. Evaluated on our FastCWM-Bench suite across five rigid-body and articulated domains plus a held-out split, FastCWM runs at $0.38\times$ real-time playback pacing ($1.85$ s per $0.71$ s chunk on five H$100$ GPUs) while keeping interactive edit latency to $3.73$ s ($4.3$ s warm start) and reaching $83.1\%$ task success. We plan to release the model weights and source code.
