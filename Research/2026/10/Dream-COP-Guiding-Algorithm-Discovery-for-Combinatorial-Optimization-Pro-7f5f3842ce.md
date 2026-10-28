---
title: "Dream-COP: Guiding Algorithm Discovery for Combinatorial Optimization Problems in an Experience World"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36618"
tags: ["Dream-COP", "组合优化", "经验世界"]
---

# Dream-COP: Guiding Algorithm Discovery for Combinatorial Optimization Problems in an Experience World

提出Dream-COP在经验世界中训练策略Agent回放搜索轨迹，指导组合优化算法发现；五个COP上减少42.5%搜索请求。

[阅读原文](https://arxiv.org/abs/2610.36618)

## 内容

arXiv:2610.36618v1 Announce Type: cross
Abstract: Large language models (LLMs) enable algorithm discovery for combinatorial optimization problems (COPs) through iterative program generation and evaluation. A central challenge is how to organize search to discover better algorithms within a limited budget. Our key insight is that past search trajectories and their recorded outcomes form an experience world, which can be used to facilitate the COP solving through replay. We introduce Dream-COP, in which a \emph{policy agent} learns executable policies through \emph{dreaming} in this experience world to guide a \emph{discovery agent} in generating and refining COP programs. Specifically, policy replay provides feedback on the quality of the programs revealed and the search steps used, to guide policy selection more effectively. Across five COPs, \textsc{Dream} discovers better algorithms than fixed exploration in both heuristic component design and complete solver generation. Particularly, it matches the optimal values on KP and reduces the gap on OBPP from 2.112\% to 1.199\% while using 42.5\% fewer search requests. Moreover, the learned exploration policies transfer effectively across different COPs with the assitance of the experience world.
