---
title: "How Far Are LLMs from Symbolic Planners? An NLP-Based Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2508.01300"
tags: ["LLM规划", "符号规划器", "评估指标"]
---

# How Far Are LLMs from Symbolic Planners? An NLP-Based Perspective

将LLM规划评测重构为NLP任务并分三步评估计划质量，实验发现非空计划平均仅3.55个动作可执行，而符号规划最优解平均长度9.47，LLM仍远逊于符号规划器。

[阅读原文](https://arxiv.org/abs/2508.01300)

## 内容

arXiv:2508.01300v2 Announce Type: replace
Abstract: AI planning provides agents the ability to act autonomously towards achieving a goal in a given environment. Recent advances in Large Language Models (LLMs) have introduced the prospect of using unstructured input for planning, making LLMs in planning an active area of research, especially for supporting autonomous agents. However, LLMs remain unreliable as long-horizon planners, since some of the plans they produce contain mistaken or hallucinated actions; executing such plans could lead to unexpected and harmful outcomes. Existing benchmarks for LLMs in planning primarily rely on binary evaluation metrics, providing limited insight into the quality of plans that do not achieve the goal, and how far those are from becoming valid. In this paper, we frame the evaluation of LLMs in planning as a natural language processing (NLP) task, as LLMs are themselves NLP models. We propose a pipeline comprising three NLP-based steps that assess plan quality from complementary perspectives, followed by a symbolic planning step to achieve a valid plan, to provide a finer-grained understanding of the quality of invalid plans. In our experiments, we find no clear evidence of logical derivation or state-tracking during LLM plan generation -- on average, for all non-empty plans, only 3.55 actions per plan are executable, despite symbolically-generated optimal plans having an average length of 9.47 actions, which suggests that LLMs are still far from the reliability of symbolic planners. Our suite of metrics is further used to investigate patterns in LLM plan generation over time, and can provide a useful metric for assessing the quality of individual invalid plans.
