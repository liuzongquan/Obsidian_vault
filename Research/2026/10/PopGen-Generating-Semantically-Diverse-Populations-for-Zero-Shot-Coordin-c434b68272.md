---
title: "PopGen: Generating Semantically Diverse Populations for Zero-Shot Coordination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15969"
tags: ["PopGen", "零样本协作", "多智能体"]
---

# PopGen: Generating Semantically Diverse Populations for Zero-Shot Coordination

提出PopGen用LLM生成语义多样智能体种群，训练合作者在四个协作环境中提升零样本协作和最差情况表现。

[阅读原文](https://arxiv.org/abs/2610.15969)

## 内容

arXiv:2610.15969v1 Announce Type: new
Abstract: In multi-agent reinforcement learning, exposing a cooperator to partners with diverse strategies during training is key to better collaboration at test time. However, existing methods typically rely on trajectory-level proxies to measure diversity, which may label two distinct trajectories of the same strategy as diverse. Instead, our key insight is to leverage LLMs' ability to describe behaviorally distinct agents in environments, similar to how humans can recognize high-level strategies. To this end, we introduce PopGen, a framework that synthesizes semantically diverse agents from scratch using LLMs. PopGen first generates a diverse set of textual descriptions of agent behaviors, then translates each behavior into a code policy that can be executed within the environment. We show that cooperators trained against PopGen populations achieve robust zero-shot cooperation with unseen partners, outperforming population-play baselines across four collaborative environments. We further show that semantic diversity scales with PopGen population size, improving the cooperator's worst-case performance, and we identify design choices that preserve population quality while maximizing diversity. Our code is available at https://github.com/labicon/PopGen.
