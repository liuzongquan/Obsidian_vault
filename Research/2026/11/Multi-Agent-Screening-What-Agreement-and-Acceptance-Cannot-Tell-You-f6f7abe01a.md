---
title: "Multi-Agent Screening: What Agreement and Acceptance Cannot Tell You"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12705"
tags: ["多智能体筛选", "召回上界", "一致性"]
---

# Multi-Agent Screening: What Agreement and Acceptance Cannot Tell You

分析多智能体筛选场景中一致性、接受率等证据的极限，指出召回只能靠抽样未通过项估计。

[阅读原文](https://arxiv.org/abs/2611.12705)

## 内容

arXiv:2611.12705v1 Announce Type: cross
Abstract: When AI agents screen items for a costly human assessor, as in agentic search, e-discovery and AI reviewing of papers, only what they pass gets judged. We show what each kind of evidence can establish about their errors, even with unlimited data. Agreement shows that agents concur, not that they are right, however many there are. Acceptance by the assessor gives precision but only a lower bound on recall. Knowing which agents found which relevant items gives an upper bound on recall if agents' finds are not negatively correlated, and caps what one more agent can add if agents are interchangeable. Without assumptions about the agents, recall can be pinned down only by judging items they did not pass: a random sample of these estimates how many relevant items were missed, to any chosen accuracy, and the sample needed does not grow with the number of agents.
