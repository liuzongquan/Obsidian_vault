---
title: "Sampling Is Not Curiosity: Why LLM Agents Should Investigate"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10501"
tags: ["LLM智能体", "好奇心", "探索"]
---

# Sampling Is Not Curiosity: Why LLM Agents Should Investigate

论文主张当前LLM智能体只是随机探索，未具备基于预测结构的真正好奇心。

[阅读原文](https://arxiv.org/abs/2611.10501)

## 内容

arXiv:2611.10501v1 Announce Type: new
Abstract: LLM agents are increasingly used for open-ended tasks, very common in research scenarios where they are required to explore, investigate, or act curiously. At inference time, an LLM is a fixed map from context to next-token distribution, the pretrained weights determine the function, and only its conditioning changes as context accumulates. Mechanisms like temperature, best-of-N, tree search, or RAG vary how the distribution is sampled or what it is conditioned on, but do not update the agent's model of the environment. We argue that current LLM agents do not explore curiously; they explore stochastically. From how curiosity is understood in the RL literature, it requires a predictive structure over how the environment responds to the agent's actions, which improves online from current interaction, drives action selection through its predicted improvement, and persists beyond the context window. Additionally, in its open-ended form, the agent should intrinsically originate what to investigate. Thus, we propose a framework defining curiosity in LLM agents, reserving the term for systems that satisfy it. In doing so, we identify the research directions its implementation opens up.
