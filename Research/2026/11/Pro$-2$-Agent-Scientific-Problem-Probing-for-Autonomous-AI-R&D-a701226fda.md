---
title: "Pro$^2$ Agent: Scientific Problem Probing for Autonomous AI R&D"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25357"
tags: ["Pro² Agent", "MLE-Bench", "问题状态"]
---

# Pro$^2$ Agent: Scientific Problem Probing for Autonomous AI R&D

提出Pro² Agent以问题状态驱动自主AI研究，MLE-Bench奖牌率达70.7%。

[阅读原文](https://arxiv.org/abs/2611.25357)

## 内容

arXiv:2611.25357v1 Announce Type: new
Abstract: Large language model (LLM) agents can now autonomously conduct AI research by writing code and running experiments. They typically do so by iteratively optimizing a codebase, while ignoring the problem structure behind the task. This formulation is effective on simpler tasks, but on difficult problems it often gets stuck in the wrong solution region because the agent never explicitly represents its understanding of the problem. We introduce Pro$^2$ Agent, which shifts the primary state of autonomous AI research from a codebase state to a Problem State: an explicit structure of what problems prevent success and which solutions are likely to address them. Pro$^2$ Agent initializes the Problem State through comprehensive analysis of available resources and constraints. It then performs targeted research to relate the identified problems to candidate solutions. Through controlled hypothesis testing, the agent updates the importance of a suspected problem or the benefit brought by a candidate solution. On the complete MLE-Bench, Pro$^2$ Agent matches the best reported medal rate (70.7%) under the standard 24-hour budget and reaches 76.0% with a 48-hour budget, the highest medal rate reported on the complete benchmark. It also achieves competitive performance on PostTrainBench. In addition, it produces research notes for each task that make the research process transparent and reusable by human researchers.
