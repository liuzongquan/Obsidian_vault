---
title: "Towards Hyper Agents for Long-Horizon Computer Use: Harness Mechanisms in openJiuwen"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36988"
tags: ["openJiuwen", "OSWorld", "电脑操作智能体"]
---

# Towards Hyper Agents for Long-Horizon Computer Use: Harness Mechanisms in openJiuwen

提出面向长程电脑操作智能体的harness机制，含状态管理、执行前探测与执行后验证，OSWorld-Verified达93.5%，高于最强榜上成绩3.3点。

[阅读原文](https://arxiv.org/abs/2611.36988)

## 内容

arXiv:2611.36988v1 Announce Type: new
Abstract: Computer-use agents operate real desktop applications through the screen, and a single task can take dozens of steps across several applications. Over such long horizons, three challenges recur: state and context drift, as screenshots crowd out the instruction and the progress that matters most never appears on screen; a knowledge gap, as the agent starts from a wrong picture of the installed software, the named resources and whether the task can be done at all; and error accumulation, as GUI outcomes are only partly observable and an uncaught error becomes the starting state of every later step. We propose a set of harness mechanisms that address these challenges around one fixed general model, with no training and no extra model calls in the main loop. State and Context Management keeps task-wide facts in fixed positions, bounds the screenshots in view and tracks for the model the budget, unsaved work and repeated failures it cannot see. Probing Before Acting checks the task against the machine in a read-only pass before the first action and ends a task as infeasible only with evidence. Verifying After Acting makes every desktop action report what it actually did, with an explicit mark and a fresh capture of its window. Implemented on openJiuwen's agent-core and evaluated on OSWorld-Verified, the harness achieves 93.5%, 3.3 percentage points above the strongest leaderboard entry and 10.1 percentage points above Anthropic's own agent for the same model, and removing any one mechanism lowers accuracy or raises cost.
