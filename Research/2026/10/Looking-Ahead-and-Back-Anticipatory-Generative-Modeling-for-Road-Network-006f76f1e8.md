---
title: "Looking Ahead and Back: Anticipatory Generative Modeling for Road-Network Trajectories"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13131"
tags: ["Foresight", "轨迹生成", "路网"]
---

# Looking Ahead and Back: Anticipatory Generative Modeling for Road-Network Trajectories

将路网轨迹生成重构为生成式路径规划，提出预期生成建模范式与Foresight模型，通过预期-选择-更新-再预期循环解决路口转移选择，超越现有基线。

[阅读原文](https://arxiv.org/abs/2610.13131)

## 内容

arXiv:2610.13131v1 Announce Type: new
Abstract: Trajectory generation underpins urban applications such as traffic management and urban planning. Within road networks, vehicle movement along road segments is largely deterministic, whereas transitions at intersections are critical--multiple outgoing paths may appear equally plausible, yet they can lead to substantially different downstream routes. Existing generative methods such as diffusion models simulate location sequences and fail short of next transition selection, even producing trajectories that drift off the road network. To fill this gap, we advocate a fundamental shift: moving beyond location simulation toward behavior modeling on the road network. In this paper, we revisit trajectory generation through the lens of generative route planning, and introduce a new graph-constrained generative paradigm, Anticipatory Generative Modeling, which resolves next transition selection by incorporating the Anticipation of how the future route may unfold toward the destination. Concretely, we propose a novel generative model named Foresight that formulates a probabilistic model for an "anticipate--select--update--re-anticipate" loop that enables longer-term foresight while continuing sequential generation along the historical trajectory. Extensive experiments demonstrate that Foresight wins state-of-the-art baselines.
