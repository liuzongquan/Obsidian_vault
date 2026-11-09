---
title: "Can LLMs Take Retrieved Information with a Grain of Salt?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06919"
tags: ["上下文确定性", "RAG", "可靠性"]
---

# Can LLMs Take Retrieved Information with a Grain of Salt?

评测八个LLM是否随检索上下文的不确定性调整回答，用先验提示回灌与重校准把顺从错误降低25%。

[阅读原文](https://arxiv.org/abs/2605.06919)

## 内容

arXiv:2605.06919v2 Announce Type: replace
Abstract: Large language models have demonstrated impressive retrieval-augmented capabilities. However, a crucial area remains underexplored: their ability to appropriately adapt responses to the certainty of the retrieved information. It is a limitation with real consequences in high-stakes domains like medicine and finance. We evaluate eight LLMs on their context-certainty obedience, measuring how well they adjust responses to match expressed context certainty. Our analysis reveals systematic limitations: LLMs fail to reproduce their prior outputs after observing an uncertain context, respond to expressed certainties in a distorted way, and overrely on complex contexts. To address these, we propose an interaction strategy combining prior reminders (feeding the model's own context-free answer back into the prompt), context-certainty recalibration, and context simplification. This approach reduces obedience errors by 25% on average, without modifying model weights, demonstrating the efficacy of interaction design in enhancing LLM reliability. Our contributions include a principled evaluation metric, empirical insights into LLMs' uncertainty handling, and a portable strategy to improve context-certainty obedience across diverse LLMs.
