---
title: "Shell or Screen? Benchmarking Personal Assistant Agents on a Computer in Use"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04217"
tags: ["ShellOrScreen", "个人助理Agent", "Claude Opus 5.5"]
---

# Shell or Screen? Benchmarking Personal Assistant Agents on a Computer in Use

提出ShellOrScreen基准含207项任务，最强Claude Opus 5.5成功率59.9%，多数模型不足半数。

[阅读原文](https://arxiv.org/abs/2612.04217)

## 内容

arXiv:2612.04217v1 Announce Type: new
Abstract: We consider a personal assistant agent that works on the same computer as its user. A request states only part of what the user means. The rest is left to common ground, the knowledge the user assumes the assistant shares. Following the request to the letter can still produce the wrong result. The assistant therefore has to notice the situation on the computer and use it to infer what the user means. We introduce ShellOrScreen, a benchmark in which the situation is in the state of the computer, and no request mentions it. Its 207 tasks test whether an assistant can use the situation to decide what to do, when to do it, and whether to use the shell or the screen. We evaluate 15 models, including flagship models from several developers. The best, Claude Opus 5.5, succeeds on 59.9% of tasks, and 13 of the 15 models succeed on fewer than half. In follow-up experiments on seven of the models, two published rules for choosing between the shell and the screen leave average success close to the unguided baseline. By contrast, giving the models a reminder and the facts of the situation raises average success from 37.5% to 67.9% and narrows the gap between models. Also stating what the user means raises the average to 82.2%, and all seven succeed on at least three-quarters of the tasks. Yet when a user hands over work and leaves the rest unsaid, current models differ widely and often fail.
