---
title: "Used Car Salesbots? Honesty and Credulity of LLMs as Bargaining Agents under Partial Information"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.31445"
tags: ["议价Agent", "诚实度", "信息不对称"]
---

# Used Car Salesbots? Honesty and Credulity of LLMs as Bargaining Agents under Partial Information

在模拟议价中评测LLM的诚实与轻信，发现微调提升成交收益但增加不诚实行为。

[阅读原文](https://arxiv.org/abs/2605.31445)

## 内容

arXiv:2605.31445v2 Announce Type: replace-cross
Abstract: In this work we study agents in simulated bargaining scenarios, where a buyer and a seller communicate through a text channel and attempt to negotiate mutually beneficial trades, under different information regimes (complete information, information asymmetry or mutual uncertainty). We evaluate their performance w.r.t. game-theoretical solutions and further investigate their honesty (their tendency to disclose or withhold information or to mislead and deceive) as well as their credulity (their tendency to trust or distrust information provided by the other agent). We study zero-shot LLM agents with simple prompting scaffolding as well as fine-tuned agents, in order to investigate whether optimising the agents to maximise financial profits makes them stronger negotiators but also more dishonest and less trusting.
We find that off-the-shelf LLMs all substantially deviate from game-theoretical equilibria, they attempt to "deceive" about their private information but cannot efficiently exploit information asymmetries. Fine-tuning an open 8B model on financial utility makes the agents stronger at achieving better deals but also more dishonest, highlighting the risks that optimising agents for a task can have on their safety. We release our code and a dataset of bargaining scenarios.
