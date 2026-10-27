---
title: "Unified Context Evolution for LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.02304"
tags: ["统一上下文演化", "ALFWorld", "经验库"]
---

# Unified Context Evolution for LLM Agents

将智能体经验外化为四类可演化上下文单元库并按时用打分剪枝，ALFWorld成功率由75.4%升至96.3%。

[阅读原文](https://arxiv.org/abs/2606.02304)

## 内容

arXiv:2606.02304v2 Announce Type: replace
Abstract: LLM-based agents can solve multi-step interactive tasks by combining reasoning with environment feedback, yet each episode starts from the same fixed context and any useful strategy discovered along the way is lost once the task ends. Existing approaches either limit learning to the current task or pool all experience into a single untyped store, without distinguishing knowledge types, tracking quality through use, or balancing what the library still lacks. We introduce Unified Context Evolution (UCE), a gradient-free framework that externalizes agent experience into an evolving library of typed Evolvable Context Units (ECUs). UCE decomposes experience into four complementary types (Memory, Strategy, Workflow, and Skill), each generated from trajectories under type-specific conditions, retrieved at decision time, scored through repeated usage outcomes, and pruned when no longer valuable. A scheduling module allocates each cycle's generation budget toward the types where the library is weakest. Across two interactive benchmarks, UCE raises ALFWorld success from 75.4% to 96.3% and WebShop task score from 45.1% to 61.3%, and remains effective across alternative actor reasoning backbones without model retraining.
