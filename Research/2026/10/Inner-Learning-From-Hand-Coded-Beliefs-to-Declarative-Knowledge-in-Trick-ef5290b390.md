---
title: "Inner-Learning: From Hand-Coded Beliefs to Declarative Knowledge in Trick-Taking Games"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38304"
tags: ["Skat", "声明式知识", "信念状态"]
---

# Inner-Learning: From Hand-Coded Beliefs to Declarative Knowledge in Trick-Taking Games

论文将Skat出牌程序的硬编码信念规则提取为声明式语言，并加入基数约束，自对弈显示胜率提升。

[阅读原文](https://arxiv.org/abs/2610.38304)

## 内容

arXiv:2610.38304v1 Announce Type: new
Abstract: We present a declarative approach to belief-state modeling in trick-taking card games. Starting from a state-of-the-art Skat player, we automatically extract its hand-coded inference rules into a domain-specific language built on the primitive $\neg\mathsf{holds}(P,C)$, denoting that player $P$ cannot hold any card in set $C$. Round-trip code generation verifies that the extracted rules reproduce the original engine's intended behavior, up to three audited bugs in the original that the declarative engine corrects. We then grow the rule base through symmetric derivation and annotation of an expert strategy document---unifying code, symmetry, and expertise in one representation. We extend the knowledge representation with \emph{cardinality constraints}: at-most-$k$ and at-least-$k$ bounds on the cards a player holds from a named group, expressed in the same declarative language and enforced at world-generation time. Confidence parameters connect symbolic rules to probabilistic belief updates. Self-play evaluation shows the declarative engine measurably improving winning percentage and score over the original hand-coded engine, with the extracted rules, the human-annotated rules, and the cardinality constraints each contributing to the effect.
