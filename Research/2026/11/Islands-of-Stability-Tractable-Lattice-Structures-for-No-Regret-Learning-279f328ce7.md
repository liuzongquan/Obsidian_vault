---
title: "Islands of Stability: Tractable Lattice Structures for No-Regret Learning of Super-Stable Matchings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37236"
tags: ["稳定匹配", "无遗憾学习", "LLM路由"]
---

# Islands of Stability: Tractable Lattice Structures for No-Regret Learning of Super-Stable Matchings

研究基于成对比较的在线稳定匹配学习，给出P2ETG的子线性遗憾算法与利用格结构的PrefLID，并应用于流式LLM路由场景。

[阅读原文](https://arxiv.org/abs/2611.37236)

## 内容

arXiv:2611.37236v1 Announce Type: new
Abstract: The stable matching problem has long served as a foundational model for two-sided market design, yet classical solutions assume that complete preference orderings are known in advance. We study an online version of this setting, motivated by the challenges of learning a stable matching in a repeated game. Operating directly on pairwise comparative feedback, we study practical settings where agents observe only comparative outcomes. This forms a more natural representation of preference elicitation, obviating the need to assign ordinal scores to represent preferences using numerical scores. Operating on direct pairwise feedback, we first present a learning algorithm, $\mathsf{P2ETG}$, with provable sublinear regret guarantees with respect to achieving any stable matching. Next, we present $\mathsf{PrefLID}$, an algorithm which exploits the lattice structure of stable matchings and the concept of super-stability, identifying matchings that remain stable under every linear extension of the partial preferences. This concept connects common stable matchings among different refinements of a bipartite partial order into connected graphs (termed islands). We demonstrate that these islands reveal structural properties of the preference-refinement space that can be exploited for more efficient super-stable matching search over partial orders. This allows $\mathsf{PrefLID}$ to sample more efficiently, making only the pairwise comparisons needed to resolve the problem structure within a single island. We provide a tractable means to construct this island structure, enabling its use in an efficient online setting. We illustrate our applicability through a natural application to LLM routing, where agents must be matched to tasks in a streaming setting, and further provide corresponding empirical results to corroborate the theoretical properties.
