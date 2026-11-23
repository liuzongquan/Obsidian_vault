---
title: "MLE Agents: Autonomous ML Engineering in Large-scale Recommendation Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23910"
tags: ["MLE Agent", "推荐系统", "A/B测试"]
---

# MLE Agents: Autonomous ML Engineering in Large-scale Recommendation Systems

构建人机协同MLE智能体，在大规模搜索排序中完成1097个实验，最佳模型A/B测试提升搜索量0.23%。

[阅读原文](https://arxiv.org/abs/2611.23910)

## 内容

arXiv:2611.23910v2 Announce Type: replace
Abstract: The typical workflow for improving large-scale ranking and recommendation models is slow and tedious: an engineer forms a hypothesis, implements it as a code change, trains a model, and evaluates it both offline and online, often relying on their own intuition and experience along the way. Autonomous LLM agents promise to speed this up by running the loop on their own, but it is still unclear whether they can do this in industry-scale systems rather than on benchmarks or small proxy tasks. We build human-on-the-loop machine learning engineer (MLE) agents that propose, implement, train, and evaluate model changes on large-scale search rankers. Engineers retain control over objective design, search direction, and final-model review. We identify three obstacles that make this industry setting challenging: feedback takes hours per experiment, offline metrics do not always predict online impact, and improvements saturate after the early wins. We address these with parallel training runs, an objective calibrated to match online impact, and careful context engineering. In one campaign, the system ran 1,097 completed candidate experiments and accepted 325, a 29.6\% acceptance rate compared with 15.6\% in the earlier campaign under a different objective and search constraint. Its best model increases search volume by 0.23\% in an A/B test of large scale. Several improvements were architectural changes the team had never tried, drawn from the broader industry and literature, suggesting that MLE agents can explore regions of the design space that human intuition overlooks. We find that the design of the harness around the model matters: intuition suggests that a stronger underlying model is enough, but in our experience, the design of the loop around it is just as critical. More broadly, our work shows that autonomous agents can do real machine-learning engineering in industry-scale systems.
