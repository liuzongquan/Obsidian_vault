---
title: "GLOBE: Evolving Structured Agentic Memory for E-commerce Product Optimization in Generative Search"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23709"
tags: ["GLOBE", "智能体记忆", "电商优化"]
---

# GLOBE: Evolving Structured Agentic Memory for E-commerce Product Optimization in Generative Search

GLOBE将生成式搜索下的商品优化策略存为可演化行为手册，通过编辑、反思与审核实现持续自我改进。

[阅读原文](https://arxiv.org/abs/2610.23709)

## 内容

arXiv:2610.23709v1 Announce Type: new
Abstract: Optimizing product listings for generative search requires language agents not only to rewrite effectively but also to continually self-improve by retaining successful strategies across diverse categories. However, existing approaches often treat structured listings as free-form text, leaving effective strategies implicit in prompts, search trajectories, or rewritten outputs rather than accumulating them as a reusable agentic memory. To address this limitation, we introduce GLOBE, an agentic framework that drives continual self-improvement by storing optimization knowledge in an evolving handbook of explicit, field-scoped behaviors. In each episode, an Editor applies relevant behaviors and receives rank-based feedback, which a Reflector converts into behavior updates. Crucially for dependable execution in real-world settings, a Moderator removes redundant proposals, a Curator commits accepted changes, and consistently harmful behaviors are deactivated. This cycle transforms episodic feedback into a persistent, field-scoped optimization memory. Experiments show that structured behaviors outperform monolithic prompt optimization, while feedback-driven evolution and moderation further improve effectiveness and reduce downside risk. The learned behaviors also remain effective on unseen product categories, suggesting that agentic memory evolution supports interpretable and transferable product optimization.
