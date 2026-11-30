---
title: "Language-Action Decoupling: Speech as a Weak Proxy for Action in LLM Hierarchies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36778"
tags: ["多智能体模拟", "Llama-3.3", "资源分配"]
---

# Language-Action Decoupling: Speech as a Weak Proxy for Action in LLM Hierarchies

在Llama-3.3-70B模拟交易公司中发现，经理智能体的语言与资金分配脱节，资本威胁措辞不足1%但分配差达0.30。

[阅读原文](https://arxiv.org/abs/2611.36778)

## 内容

arXiv:2611.36778v1 Announce Type: new
Abstract: LLM simulations of organizations are often read through their transcripts. We ask whether a manager agent's reviews reveal the consequences of its resource decisions. In a simulated trading firm run on a single model, Llama-3.3-70B-Instruct, a founder sets competitive pressure, a manager reviews two ranked traders, and two incentive regimes give simulator ground truth for signal withholding and position misreporting. When the manager also divides a fixed capital pot (Setup B), its language and its allocations come apart. Explicit capital-threat phrases appear in 0.3% of its messages and stay below 1% at every pressure level. Its mean allocation gap, out of a pot of 2.0, is 0.55 under directives without rank consequences and 0.85 when consequences are attached, a difference of 0.302 (95% CI [0.155, 0.435]). The response peaks at an intermediate pressure level and is weaker when that level is excluded. In the 21% of reviews where both tone and capital movement have a direction, the two tend to agree, so the risk is understatement rather than deception: a monitor reading only for explicit pressure could miss consequential differences in resources. Monitoring agents that control resources should therefore track allocations alongside messages.
