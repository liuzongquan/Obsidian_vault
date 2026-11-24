---
title: "Tracing Attacker Diversity Reduction in Adaptive LLM Red Teaming"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29960"
tags: ["红队测试", "ADR下降", "成功偏差"]
---

# Tracing Attacker Diversity Reduction in Adaptive LLM Red Teaming

追踪自适应红队中攻击多样性收窄的起点，发现冻结防御者时ADR在第12轮降至0.496，收窄主要源于仅以成功为奖励。

[阅读原文](https://arxiv.org/abs/2611.29960)

## 内容

arXiv:2611.29960v1 Announce Type: cross
Abstract: Reinforcement learning can increase the success of automated red teaming but it also narrows the attack vector. This study asks where in the attacker-defender-judge learning loop does the narrowing begin and which mechanisms lead to a narrowing attack. Six mechanisms (defender adaptation, success edge, reward reinforcement, row cap, update size, and measurement) are tested across three experiment arms (co-trained, frozen defender, half learning rate) for twenty-four iterations. A frozen defender narrows attack diversity retention (ADR) earlier 0.496 relative to co-trained 0.891 at iteration twelve. Defender updates delay narrowing but dont prevent it. Successful attacks ("winners") have narrower attack diversity than the full set of generated attacks. Attacks closest to previous winners succeed 10-15 percentage points more often than those closest to previous failures. This winner-neighbor advantage holds after a defender update and for a fixed defender too. Attacks with a common opening have a common-opening advantage of 5-16 percentage points. The training row cap and update size account for little impact on ADR, and attack length accounts for only part of the ADR decrease. Narrowing appears to originate from the success only reward through the group-relative training advantage to the attacker update, with a persistent success edge setting the direction.
