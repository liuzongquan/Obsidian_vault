---
title: "PlayCompass: Recursive Self-Improvement for Game Generation with Visually Grounded Evolving Rubrics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36378"
tags: ["PlayCompass", "游戏生成", "自我改进"]
---

# PlayCompass: Recursive Self-Improvement for Game Generation with Visually Grounded Evolving Rubrics

论文提出无需训练的递归游戏开发框架PlayCompass，用固定锚定细则加演化细则迭代改进，55个任务平均提升14.0分且token少32%。

[阅读原文](https://arxiv.org/abs/2611.36378)

## 内容

arXiv:2611.36378v1 Announce Type: new
Abstract: Coding agents can turn text briefs into playable games whose initial builds often lack content depth and visual polish. A fixed rubric can miss opportunities for improvement that emerge as a game changes, and short gameplay recordings can omit the states needed to verify an improvement. We present PlayCompass, a training-free framework for recursive game development that pairs a fixed anchor rubric for core requirements with an evolving rubric for improvement targets. Each round, PlayCompass uses gameplay frames from the current build to propose new targets and check which targets have been met. It ranks open targets using a theme library distilled from scored tasks outside the evaluation set and frozen before evaluation. After each accepted revision, showcase demos capture the core loop and changes to inform the next rubric update. On 55 GameCraft-Bench tasks with one model in every role, PlayCompass improves the native coding agent on every task, by 14.0 points on average, and outperforms a fixed-rubric loop by 5.4 points with 32% fewer tokens; human raters prefer its games on 25 of 30 tasks.
