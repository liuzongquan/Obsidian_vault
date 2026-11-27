---
title: "SearchWorld: Spatial Value-Grounded Imagination for UAV Object Search via World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.09335"
tags: ["SearchWorld", "世界模型", "UAV搜索"]
---

# SearchWorld: Spatial Value-Grounded Imagination for UAV Object Search via World Models

提出结合空间记忆与价值引导想象的世界模型SearchWorld，在UAV-ON上把成功率提升至23.8%（此前最强19.5%）。

[阅读原文](https://arxiv.org/abs/2610.09335)

## 内容

arXiv:2610.09335v2 Announce Type: replace
Abstract: Autonomous unmanned aerial vehicle (UAV) object search involves a closed loop of perception, decision-making, and action under partial observability. Urban environments pose several challenges: large search areas and narrow egocentric views limit coverage, dense 3D geometry constrains safe motion, and open-world instructions require identifying a specific target among distractors. Many existing methods mitigate partial observability through explicit maps or memory representations, yet remain largely reactive, reasoning over past observations without explicitly predicting future states. World models enable prospective reasoning through imagined rollouts. However, image-generating world models can incur high inference latency, while spatially grounded planning remains challenging for latent world models. We propose SearchWorld, a recurrent state-space world model that connects explicit spatial memory with value-guided imagination. The model maintains BEV exploration and obstacle memory and decodes a task-aware spatial value layer to guide search. A cognition-action network uses this learned spatial value prior to improve the policy through imagined rollouts, without training a separate scalar critic. Training progresses from world-model learning to expert imitation and imagination-based exploration refinement. On UAV-ON, SearchWorld improves the success rate to 23.8% (19.5% for the strongest published agent) and raises oracle success to 35.5%, while remaining robust on unseen scenes (19.9% success rate). By grounding imagination in explicit spatial representations, SearchWorld enables UAV agents to plan prospectively rather than react.
