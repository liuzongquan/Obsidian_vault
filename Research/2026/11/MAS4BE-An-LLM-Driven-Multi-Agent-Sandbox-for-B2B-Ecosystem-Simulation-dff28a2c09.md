---
title: "MAS4BE: An LLM-Driven Multi-Agent Sandbox for B2B Ecosystem Simulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36894"
tags: ["MAS4BE", "多智能体沙盒", "B2B仿真"]
---

# MAS4BE: An LLM-Driven Multi-Agent Sandbox for B2B Ecosystem Simulation

MAS4BE把B2B资源分配重构为LLM多智能体生态仿真，已在真实销售环境部署，A/B测试中能复现转化轨迹并提升下游预测AUC。

[阅读原文](https://arxiv.org/abs/2611.36894)

## 内容

arXiv:2611.36894v1 Announce Type: new
Abstract: B2B e-commerce platforms sell services such as paid memberships and advertising to large merchant populations, making the allocation of limited sales resources a central planning problem. Existing approaches typically rank merchants by predicted purchase propensity to prioritize outreach. Although effective at merchant ranking, these models learn only static associations from historically observed sales actions; they struggle to capture the state evolution and interaction processes underlying purchase propensity, let alone simulate the outcomes of alternative resource allocations before execution.
To address these limitations, we present MAS4BE, an LLM-driven multi-agent sandbox that recasts B2B resource allocation as ecosystem simulation. It transforms longitudinal operational logs into an executable environment in which stateful customer and sales agents co-evolve through repeated interactions, linking individual decisions to population dynamics. This design makes population trajectories traceable, enables interpretable, model-based what-if analysis of alternative resource allocations, and generates transferable population signals for downstream tasks.
MAS4BE has been deployed for daily decision support in a real B2B sales environment. Results from offline experiments and a randomized online A/B test show that it faithfully reproduces daily conversion trajectories, responds coherently to contact-budget interventions, and generates population signals that improve the mean AUC-ROC of downstream prediction models. These results demonstrate MAS4BE's cross-product generalization, ability to explore resource allocations under controlled interventions, and downstream utility.
