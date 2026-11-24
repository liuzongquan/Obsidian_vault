---
title: "Energy per Successful Goal: Goal-Level Energy Accounting for Agentic AI Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.22883"
tags: ["EpSG", "能耗计量", "Agent编排"]
---

# Energy per Successful Goal: Goal-Level Energy Accounting for Agentic AI Systems

提出按成功目标计量能耗的EpG/EpSG指标与编排开销指数，在11621个目标上比较8个模型与3种硬件。

[阅读原文](https://arxiv.org/abs/2605.22883)

## 内容

arXiv:2605.22883v3 Announce Type: replace
Abstract: AI agents plan, call tools and retry failed attempts, so they decide at run time how many model calls a goal takes. Energy is commonly reported per call or per token, which cannot show the energy needed to deliver a successful goal. We introduce energy per submitted, completed and successful goal (EpG, EpCG, EpSG), which charge every attempt to its goal and distinguish completion from correctness. We also introduce the Orchestration Overhead Index (OOI), the ratio of agentic to linear EpSG, where the linear workflow is a single model call, with a rule that states when the agent's higher success rate compensates for its extra energy. We evaluate the metrics on 11,621 goals with 8 models on three hardware platforms (Intel x86, NVIDIA GB10 and Apple M4), using a measurement method that declares the window, the idle correction and the hardware boundary. Across 45 comparisons over 23 goal types, OOI ranged from 0.04x to 51.21x: the agent cost more per successful goal wherever a single call already succeeded often, and less on a calculation goal, where it handed the computation to a calculator that the single call usually got wrong. Ranking models by EpSG instead of EpG changed the chosen model in 6 of 14 rankings, because EpG can favor a model that spends little energy on each goal but often answers incorrectly. Each failed attempt added about the energy of one complete attempt, while energy per call stayed almost unchanged, so reporting per call hides what retries cost. Engineers can therefore use EpSG and OOI to choose the workflow and model that meet their success, energy and latency requirements, and the measured energy of a failed attempt to set retry budgets.
