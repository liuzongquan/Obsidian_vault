---
title: "Do Multi-Agent LLMs Explore Each Other?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.11250"
tags: ["多智能体探索", "MACE", "遗憾界"]
---

# Do Multi-Agent LLMs Explore Each Other?

指出LLM智能体互相探索不足，提出MACE结构化同伴选择框架，并给出次线性遗憾界。

[阅读原文](https://arxiv.org/abs/2607.11250)

## 内容

arXiv:2607.11250v3 Announce Type: replace-cross
Abstract: Exploration is essential for reliable autonomy in multi-agent systems, yet it remains unclear whether large language model (LLM) agents can explore effectively when interacting with one another. We show that modern LLM agents often fail to do so, exhibiting myopic and polarized interaction patterns that lead to suboptimal coordination and increased regret. We formalize this challenge as the Multi-Agent Exploration problem, modeling it as a partially observable stochastic game (POSG), in which agents must probe peers to infer their capabilities and identify effective interaction strategies. To address this, we introduce Multi-Agent Contextual Exploration (MACE), a lightweight framework that explicitly promotes exploration through structured peer selection. Across both contextual and parametric diversity settings, exploration behavior and downstream task performance substantially improve when MACE is applied. We further provide theoretical insight that MACE achieves a sublinear expected-regret bound. Overall, our results highlight a fundamental limitation of current LLM agents and underscore the importance of explicitly guided exploration for reliable multi-agent autonomy.
