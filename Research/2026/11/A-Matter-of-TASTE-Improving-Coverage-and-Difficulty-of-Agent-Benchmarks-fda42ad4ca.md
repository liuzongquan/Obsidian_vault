---
title: "A Matter of TASTE: Improving Coverage and Difficulty of Agent Benchmarks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.28556"
tags: ["TASTE", "Agent基准", "τ^c-Bench"]
---

# A Matter of TASTE: Improving Coverage and Difficulty of Agent Benchmarks

提出TASTE从工具序列演化自动生成高覆盖智能体任务，构建τ^c-Bench使Gemini-3-Flash分数从0.82-0.94降至0.28-0.61。

[阅读原文](https://arxiv.org/abs/2605.28556)

## 内容

arXiv:2605.28556v3 Announce Type: replace
Abstract: As agent capabilities advance, existing benchmarks, such as $\tau^2$-Bench, are becoming increasingly saturated. Yet constructing new benchmark tasks remains complex, costly, and labor-intensive. Moreover, the standard approach, in which scenarios are first written in natural language and then mapped to tool sequences, captures only a narrow subset of the tool-use patterns agents exercise. In this paper, we address these problems by reversing the task construction process. We propose TASTE: Task Synthesis from Tool Sequence Evolution, an automatic method that generates challenging tasks with broader tool-use coverage. TASTE utilizes an Adaptive Contrastive $n$-gram model trained on LLM-judged validity signals. This enables sampling valid tool sequences that cover a vast range of tool combinations. TASTE then selects representative sequences from the pool via clustering, instantiates them into complete benchmark tasks, and refines them through iterative difficulty evolution. Using TASTE, we construct $\tau^c$-Bench, a challenging extension of the three domains of $\tau^2$-Bench. We evaluate $11$ agent/user LLM pairs and find that models nearly saturating $\tau^2$-Bench suffer severe performance drops on our tasks (e.g., Gemini-3-Flash falls from $0.82\!-\!0.94$ to $0.28\!-\!0.61$). Beyond increasing difficulty, our generated tasks more than double the number of unique tool combinations agents must execute. Our results suggest high scores on existing benchmarks often reflect saturation rather than robust task-solving ability. By automating the generation of difficult, high-coverage benchmarks, TASTE enables continuous, scalable evaluation of future agents.
