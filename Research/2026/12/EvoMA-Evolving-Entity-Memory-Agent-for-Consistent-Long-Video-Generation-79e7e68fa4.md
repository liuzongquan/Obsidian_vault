---
title: "EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00098"
tags: ["EvoMA", "长视频生成", "实体记忆"]
---

# EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation

提出EvoMA实体记忆智能体，把记忆管理作为在线决策，分离身份与状态并用RL训练记忆更新与检索。

[阅读原文](https://arxiv.org/abs/2612.00098)

## 内容

arXiv:2612.00098v1 Announce Type: new
Abstract: Consistent long video generation requires preserving entity identity while tracking evolving states. Existing planning-based methods typically predefine entity-state trajectories and visual references, which can diverge from the actual content of generated clips and continuing user inputs. We introduce EvoMA, an Evolving Entity Memory Agent that treats memory management as an online decision-making process. EvoMA maintains a structured memory that separates persistent identities from evolving states and records state histories for characters, scenes, and objects using textual descriptions and visual references. A vision-language agent updates and queries this memory through an observe-think-act-verify loop, dynamically performing add, update, noop, and retrieve operations based on newly generated clips. Memory changes are verified against visual evidence before being committed, while retrieved entity-state references guide subsequent generation. We further train the memory agent with reinforcement learning to improve both memory updates and state retrieval. Experiments show that EvoMA improves identity consistency and state alignment in long and interactive video generation.
