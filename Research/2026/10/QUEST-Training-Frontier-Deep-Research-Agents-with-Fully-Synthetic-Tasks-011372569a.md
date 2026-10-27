---
title: "QUEST: Training Frontier Deep Research Agents with Fully Synthetic Tasks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.24218"
tags: ["QUEST", "深度研究智能体", "合成任务"]
---

# QUEST: Training Frontier Deep Research Agents with Fully Synthetic Tasks

开源2B-35B深度研究智能体系列，仅用8K合成任务训练，在八项基准接近或超过闭源前沿系统。

[阅读原文](https://arxiv.org/abs/2605.24218)

## 内容

arXiv:2605.24218v2 Announce Type: replace
Abstract: Deep research agents extend the role of search engines from retrieving keyword-matched pages to synthesizing knowledge, fundamentally changing how humans interact with information. However, frontier systems remain proprietary, while existing open agents often generalize poorly across different task types, leaving unclear how to train a broadly capable deep research agent. We release QUEST, a family of open models (ranging from 2B to 35B) that serve as general-purpose deep research agents designed to handle a wide range of long-horizon search tasks, with strong capabilities in fact seeking, citation grounding, and report synthesis. To build QUEST, we propose an effective training recipe combining mid-training, supervised fine-tuning, and reinforcement learning. Central to this recipe is a curated data synthesis pipeline based on unified rubric trees, which applies to different task types and enables synthesizing training data with verifiable rewards without human annotation. In addition, QUEST incorporates a built-in context management mechanism that enables effective long-horizon reasoning and knowledge synthesis. Using only 8K synthesized tasks, QUEST approaches or even surpasses frontier closed-source agents across eight deep research benchmarks spanning diverse task types, and achieves the best overall performance among recent open-weight agents. We released everything: models, data, and training scripts.
