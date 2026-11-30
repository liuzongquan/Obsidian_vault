---
title: "Don't Model the Price, Model the Investors: Price Forecasting through Agent Role Learning with On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37390"
tags: ["RoleCast", "投资者原型", "价格预测"]
---

# Don't Model the Price, Model the Investors: Price Forecasting through Agent Role Learning with On-Policy Distillation

提出RoleCast，把市场表示为投资者原型并用13F披露训练LLM智能体模拟持仓行为，聚合为需求后经闭式公式预测股价，优于直接预测的前沿模型。

[阅读原文](https://arxiv.org/abs/2611.37390)

## 内容

arXiv:2611.37390v1 Announce Type: new
Abstract: To date, there is limited theoretical justification to show that there exists any reliable way to reason over market information to forecast asset prices. In this work, we propose a new paradigm by forecasting prices by modeling investor behavior in response to market information. RoleCast represents the market as investor archetypes, trains an LLM agent to simulate each archetype's portfolio actions from real-life 13F disclosures, and aggregates these actions into simulated market demand that can yield price forecasts through a closed-form equation. Imitating real investors poses two challenges: investor mandates are private, leaving no direct supervision for specifying agent roles, and the reasoning behind disclosed actions is unobservable, leaving only a sparse reward per decision. RoleCast tackles these in two stages: it searches generated candidate role personas for the one whose optimized agent best reproduces the archetype's disclosed decisions, then uses this agent as a teacher that grades every token of a student's own reasoning traces, providing dense feedback on its thinking process. Experiments on U.S. equities show that RoleCast outperforms state-of-the-art reasoning LLMs that forecast prices directly.
