---
title: "Cross-Centaur: Modeling Individual Decision-Making Across Psychological Tasks with Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23157"
tags: ["Cross-Psych", "个体决策", "心理任务"]
---

# Cross-Centaur: Modeling Individual Decision-Making Across Psychological Tasks with Language Models

论文发布Cross-Psych-101并训练Cross-Centaur，跨任务预测个体决策优于现有LLM。

[阅读原文](https://arxiv.org/abs/2610.23157)

## 内容

arXiv:2610.23157v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used as computational models of human behavior. Recent models such as Centaur have advanced this goal by fine-tuning LLMs on trial-by-trial decisions from psychological experiments. However, existing large-scale behavioral datasets do not link the same participants across different tasks, so these models learn population-level regularities but are not trained to model individual-level regularities across tasks. We introduce Cross-Psych-101, a dataset of 591 participants and 261{,}551 valid decisions across 12 Bandit, Tradeoff, Structure, and Social tasks. We train Cross-Centaur to predict a participant's target-task actions from a target-task description and the source-task description paired with the same participant's source-task behavior. Cross-Centaur outperforms off-the-shelf LLMs and Centaur on held-out participants, both within and across tasks. Probing analyses suggest that its hidden states encode participant-level behavioral tendencies that transfer across tasks. These results highlight the potential of cross-task individual-level data for predicting human decision-making with language models. Cross-Pysch-101 is available at https://huggingface.co/datasets/HikaruAsano/cross-psych-101.
