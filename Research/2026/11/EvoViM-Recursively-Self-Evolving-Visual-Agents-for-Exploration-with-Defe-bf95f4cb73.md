---
title: "EvoViM: Recursively Self-Evolving Visual Agents for Exploration with Deferred Queries"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28574"
tags: ["EvoViM", "视觉Agent", "自进化"]
---

# EvoViM: Recursively Self-Evolving Visual Agents for Exploration with Deferred Queries

论文提出递归自进化视觉 Agent 框架 EvoViM，在六个任务上比 AutoMem 平均高31.3-47.6分。

[阅读原文](https://arxiv.org/abs/2611.28574)

## 内容

arXiv:2611.28574v2 Announce Type: replace
Abstract: Multimodal large language model (MLLM) agents have shown promising capabilities in task-oriented environments. However, they still struggle when queries are deferred until after exploration, requiring them to retain visual evidence before knowing which details will matter. We introduce EvoViM, a recursively self-evolving framework in which a frozen multimodal model turns its own interaction experience into one visual program for memory and skills. The program retains images and computes directly on pixels, and its operations decide how this evidence is used in each task. During memory evolution, the same model traces failures in its visual trajectories to the operations that lost or misused evidence and revises them. It also rewrites the notes and analysis tools that guide later revisions, which then build on earlier findings and skip changes that have already failed. We evaluate EvoViM with three multimodal models on six tasks covering visual matching, spatial recall, and sequential decision-making, including three tasks with deferred queries. Across the six tasks, EvoViM improves the average score over AutoMem, the strongest baseline in the main comparison, by 31.3-47.6 points on held-out episodes. Programs written once from the initial environment instructions perform substantially worse, highlighting the value of interaction experience in shaping how visual evidence is retained and used. Code and dataset are available at https://evovim.github.io/.
