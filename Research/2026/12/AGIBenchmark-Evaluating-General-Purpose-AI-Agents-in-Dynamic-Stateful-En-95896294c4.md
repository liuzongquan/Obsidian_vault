---
title: "AGIBenchmark: Evaluating General-Purpose AI Agents in Dynamic Stateful Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40700"
tags: ["AGIBenchmark", "有状态智能体", "动态环境"]
---

# AGIBenchmark: Evaluating General-Purpose AI Agents in Dynamic Stateful Environments

发布AGIBenchmark，在24类有状态任务中评测15个开源模型的纠错与结果验证能力。

[阅读原文](https://arxiv.org/abs/2611.40700)

## 内容

arXiv:2611.40700v1 Announce Type: new
Abstract: Stateful AI agents must complete tasks despite revised information and uncertain operation outcomes. AGIBenchmark evaluates these capabilities on twenty-four original synthetic task families in eight scenario groups spanning daily, enterprise, and technical requests. Every configuration receives the same tasks and tools. C0 supplies final information from the start; C1 delivers an explicit correction while preserving the same final obligations. In twelve state-changing families, C2 returns an ambiguous operation status in two hidden worlds: the operation either took effect or did not. Task-specific scorers evaluate final-state goal completion, applicable process constraints, and reported evidence. Fifteen open-weight models run through the official OpenHands Software Agent SDK with Ollama inference and vendor-default reasoning under a frozen resource contract, yielding 72 episodes per configuration and 1,080 overall. A separately implemented scorer reconstructed every goal outcome; task-card adjudication revised three evidence outcomes. Under C0, two configurations completed 22 of the 24 tasks, while three completed none. Across 360 configuration--task pairs, C1 produced 52 success-to-failure and 20 failure-to-success transitions. An exploratory C2 breakdown found 67 completions in 180 committed-world episodes and 14 in 180 uncommitted-world episodes, compared with 70 in 180 matched C0 episodes. Post-hoc operation-matched analysis found neither a successful target-covering state query nor a successful related retry in 0 of 310 triggered episodes. The benchmark separates ordinary completion, correction handling, and outcome verification, with exact task-level outcomes and documented configuration differences.
