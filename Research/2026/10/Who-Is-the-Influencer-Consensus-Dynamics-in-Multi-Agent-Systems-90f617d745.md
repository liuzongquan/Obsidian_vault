---
title: "Who Is the Influencer? Consensus Dynamics in Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31105"
tags: ["多智能体", "共识动态", "模型规模"]
---

# Who Is the Influencer? Consensus Dynamics in Multi-Agent Systems

混合七个模型家族实验发现，参数量更大的模型在无正确答案任务中主导群体共识。

[阅读原文](https://arxiv.org/abs/2610.31105)

## 内容

arXiv:2610.31105v1 Announce Type: new
Abstract: Multi-agent LLM systems are increasingly used in practice, but their behavior is complex and hard to understand. We design a simple task to ask which model has the most influence on the final consensus when several models are mixed in one system. Experimentally, across seven model families, we find that the opinions of the other models are absorbed into the opinion of the stronger model, the one with more parameters. This happens even though the task requires no pretraining knowledge and has no correct answer. To understand this phenomenon, we interpret the agents as weighted particles moving on a simplex. Larger models carry a larger weight and therefore occupy a deeper well in the energy landscape. A large weight means strong in-context learning: a model with a large weight amplifies the majority of its context. Larger models are generally better at in-context learning, and this is what makes the larger model the influencer. We hope that this work helps to interpret multi-agent systems, whose behavior is becoming too complex for humans to understand.
