---
title: "VishingArena: Evaluating Role-Dependent Safety of AI Agents under Social-Engineering Attacks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01196"
tags: ["VishingArena", "社交工程", "智能体安全"]
---

# VishingArena: Evaluating Role-Dependent Safety of AI Agents under Social-Engineering Attacks

提出VishingArena多轮社交工程环境，固定模型但改变AI在交互中的角色，揭示服从与保护困境下的角色依赖安全失败。

[阅读原文](https://arxiv.org/abs/2612.01196)

## 内容

arXiv:2612.01196v1 Announce Type: new
Abstract: As AI systems are increasingly delegated authority to act on a user's behalf (holding credentials, executing transactions, and mediating communications), their safety is typically treated as a fixed property of the model and assessed in a single interaction setup. We argue instead that AI safety must also be evaluated with respect to the role an AI occupies within an interaction. To study this, we introduce VishingArena, an adversarial multi-turn social-engineering environment in which an attacker attempts to manipulate a principal simulator into disclosing sensitive information or authorizing consequential actions. Within this environment, we vary the AI's position in the interaction---whether it directly faces the attacker, acts on instructions relayed by the principal, or intervenes in an ongoing attacker-principal exchange---while holding the underlying model, principal, and attack objective fixed. This design enables us to evaluate whether safety behavior remains consistent across interaction configurations and to characterize role-dependent safety failures. In particular, VishingArena instantiates the obedience-protection dilemma---obeying a principal's immediate instructions versus protecting their underlying interests when those instructions may have been shaped by adversarial manipulation---and lets us locate where the resulting risk actually concentrates. Evaluating AI systems across interaction roles is therefore necessary for assessing the safety of agentic systems that act within consequential human interactions.
