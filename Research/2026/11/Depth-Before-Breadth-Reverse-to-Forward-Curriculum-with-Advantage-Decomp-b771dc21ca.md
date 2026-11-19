---
title: "Depth Before Breadth: Reverse-to-Forward Curriculum with Advantage Decomposition for LLM Agent"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24697"
tags: ["LLM Agent", "强化学习", "逆向课程"]
---

# Depth Before Breadth: Reverse-to-Forward Curriculum with Advantage Decomposition for LLM Agent

提出配对优势与逆向前向课程，在ALFWorld和WebShop上提升LLM智能体成功率。

[阅读原文](https://arxiv.org/abs/2611.24697)

## 内容

arXiv:2611.24697v1 Announce Type: new
Abstract: Reinforcement learning (RL) has become a common approach for training large language model (LLM) agents on long-horizon tasks. However, learning from sparse terminal rewards makes credit assignment and exploration difficult. We approach these challenges through a policy-induced capability region, the set of states from which the current policy can reliably complete a task. Near its boundary, an agent may need only a few actions to reach a more solvable state, even when the goal remains distant. This reduces long-horizon learning to two coupled subproblems of reaching that state and completing the task from there. We address them with paired advantages and a progressive reverse-to-forward curriculum. The advantages provide separate signals for reaching more solvable states and completing the task from them, while the curriculum expands the capability region backward along successful reference trajectories and then into off-reference states through on-policy exploration. On ALFWorld and WebShop, our method outperforms competitive agentic RL methods at both model scales, achieving success rates of 90.1%/96.1% and 80.2%/82.6% with Qwen2.5-1.5B/7B-Instruct, respectively.
