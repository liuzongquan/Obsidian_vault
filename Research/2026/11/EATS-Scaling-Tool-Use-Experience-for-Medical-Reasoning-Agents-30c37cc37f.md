---
title: "EATS: Scaling Tool-Use Experience for Medical Reasoning Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33897"
tags: ["EATS", "医疗智能体", "工具选择"]
---

# EATS: Scaling Tool-Use Experience for Medical Reasoning Agents

提出经验增强的医疗工具选择策略，从历史轨迹构建记忆并检索指导新查询，在四个公开数据集、三个多模态LLM上一致提升。

[阅读原文](https://arxiv.org/abs/2611.33897)

## 内容

arXiv:2611.33897v1 Announce Type: new
Abstract: Medical reasoning agents combine large language model (LLM) reasoning with clinical workflows and specialized neural tools. However, general-purpose LLMs receive limited training exposure to domain-specific medical tools, and the uncertainty and distributional shifts of neural tool outputs make selecting tools from simple descriptions significantly more challenging than in deterministic settings such as calculators or dictionary lookups. In this paper, we propose EATS, an experience-augmented tool selection strategy that leverages accumulated tool-use trajectories to improve tool selection in medical reasoning agents. EATS constructs a memory of past interactions, including queries, tool choices, arguments, and self-evaluated feedback, and retrieves relevant experiences to guide tool selection for new queries. As memory construction does not require ground-truth supervision, EATS scales naturally with test-time experience. We evaluate EATS on tool-augmented medical reasoning tasks, including closed-ended visual question answering and free-form report generation. Experiments on four public datasets, ChestAgentBench, CheXbench, MIMIC-CXR, and SLAKE-VQA, across three multimodal LLMs, Qwen3-VL 2B, Qwen3-VL 32B, and GPT-5.5, show consistent gains in tool selection behavior and downstream medical reasoning performance. Code is available at https://github.com/Limingyuan001/EATS.
