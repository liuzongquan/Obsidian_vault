---
title: "Solution or Skeleton? Distributional Alignment and Mode Switching in Code Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39436"
tags: ["代码模型", "延迟开头", "分布对齐"]
---

# Solution or Skeleton? Distributional Alignment and Mode Switching in Code Language Models

研究代码模型如何根据上下文区分解答与练习骨架，发现相邻函数和文件路径会触发延迟开头，并提出表征干预。

[阅读原文](https://arxiv.org/abs/2611.39436)

## 内容

arXiv:2611.39436v1 Announce Type: cross
Abstract: A Python signature with a docstring and an empty body can open a solution file or an exercise skeleton. We show that code language models resolve this ambiguity from the surrounding document and, when it resembles a skeleton, emit a \emph{deferral opener}---\ph{}, \code{pass}, or \code{raise NotImplementedError}---instead of code. Across 24 open models, a neighbouring function can decide the choice: models copy its exact stub form rather than substitute another. With nothing to copy, file-level text acts as a genre cue, and changing one word in a path raises deferral on every one of 23 comparable models. In real GitHub files, models follow skeleton neighbours at the files' own rate, but the same cue raises false deferral on real code from $0.5\%$ to $7.1\%$. Mechanistic analyses locate a late comment--code decision and a distributed reader--writer circuit. Building on this structure, we introduce representation-level interventions that outperform coarse comment bans by $8.5$ and $5.5$\pp{} in two instruction-tuned HumanEval settings, while avoiding failures caused by suppressing useful comments. The behaviour is specific to completion-style prompting and disappears under a chat template with free answers.
