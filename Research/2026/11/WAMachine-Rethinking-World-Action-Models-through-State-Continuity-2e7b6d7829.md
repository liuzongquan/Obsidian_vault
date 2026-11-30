---
title: "WAMachine: Rethinking World-Action Models through State Continuity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.34608"
tags: ["WAMachine", "世界动作模型", "推理加速"]
---

# WAMachine: Rethinking World-Action Models through State Continuity

提出有状态推理框架WAMachine，通过轨迹重映射与观测重绑定复用推理状态，观测到动作延迟加速1.47-3.05倍。

[阅读原文](https://arxiv.org/abs/2609.34608)

## 内容

arXiv:2609.34608v2 Announce Type: replace-cross
Abstract: World-Action Models (WAMs) enable future-aware control by jointly modeling actions and environment dynamics, but iterative diffusion or flow inference incurs substantial denoising latency in closed-loop control. Prior inference state offers a natural opportunity for acceleration, yet changing planning contexts, observations, and intermediate representations make direct reuse unreliable. Preserving useful computation therefore requires adapting inference state rather than reusing it as-is. To this end, we present WAMachine, a stateful inference framework that builds on state continuity to preserve and adapt inference states across three levels of computation. Across closed-loop replans, Trajectory Remapping remaps the preceding replan's state to initialize the next. Across denoising steps, Observation Rebinding performs anticipatory inference during action execution and rebinds retained state to real observations when consistency checks pass. Across Transformer layers, Residual Rescaling rescales retained residuals and refreshes them when probe checks fail. Evaluations of three representative WAM architectures show that WAMachine achieves 1.47-3.05x speedups in observation-to-action latency and 2.23-3.27x speedups in GPU inference time per replan, with limited success rate degradation.
