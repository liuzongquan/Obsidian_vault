---
title: "HERA: Assessing an Autonomous Agent for Quantum Device Measurement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39074"
tags: ["HERA", "量子器件", "自主实验"]
---

# HERA: Assessing an Autonomous Agent for Quantum Device Measurement

提出HERA智能体执行低温输运测量，盲测结论与专家一致，并展示知识库消融效果。

[阅读原文](https://arxiv.org/abs/2610.39074)

## 内容

arXiv:2610.39074v1 Announce Type: cross
Abstract: Large language model agents have begun to carry out laboratory measurements, but their scientific conclusions are useful only if they hold up under scrutiny. Demonstrating this requires controlled studies because models are stochastic and the context a model is given steers its conclusions. Here we introduce HERA, an autonomous agent designed to carry out cryogenic transport measurements of quantum devices. HERA draws on a knowledge base curated by lab members that holds measurement protocols, software tools, and literature references. We assessed HERA with a blinded trial against an expert on the stacking order of two multilayer graphene devices, an ablation of its knowledge base, and hundreds of offline replays in which models designed the trial's central measurement without running it. HERA's conclusions matched the expert's sealed conclusions on both tested devices. The ablation and the replay studies measured the impact of the knowledge base across different models, showing that with it every model designed better measurements and reasoned more soundly. To test how readily HERA extends to a new problem, we tasked it with finding and characterizing superconductivity in a different material system. This required a few hours of expert time to develop a new experimental protocol, after which HERA did both autonomously. These results show that, with a knowledge base designed for the task, language model agents are capable of sound experimental science.
