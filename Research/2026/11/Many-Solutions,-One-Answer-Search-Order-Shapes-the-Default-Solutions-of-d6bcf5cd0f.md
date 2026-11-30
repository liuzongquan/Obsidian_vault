---
title: "Many Solutions, One Answer: Search Order Shapes the Default Solutions of Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25916"
tags: ["答案同质化", "搜索顺序", "默认解"]
---

# Many Solutions, One Answer: Search Order Shapes the Default Solutions of Language Models

研究六个开源模型在有多解任务上的答案坍缩，发现默认解由搜索顺序决定，随机化呈现或搜索顺序可把有效答案多样性提升11-49个百分点。

[阅读原文](https://arxiv.org/abs/2611.25916)

## 内容

arXiv:2611.25916v2 Announce Type: replace-cross
Abstract: Language models homogenise their answers: when a problem has several correct ones, they tend to give the same one. Whether the others are lost or merely not preferred decides whether this collapse can be undone. We study six open-weight models on symbolic puzzles, ZebraLogic variants and three public planning tasks, all with known solution sets. On every task a model completed, repeated samples concentrate on one default solution far beyond uniform sampling; all 15 model pairs share defaults on both puzzle tasks, and models usually produce rarely sampled solutions when clues single them out. On held-out symbolic puzzles, with predictions fixed beforehand, a search that fills the entity with fewest candidates first matches more requests than name order in all six models (by 26 to 45 percentage points where the predictions differ), including two added after the explanation was developed; stated orders moved the outputs wherever we stated one. On both puzzle tasks, randomising the presentation or search order broadens valid answers by 11 to 49 percentage points, more than asking for a random choice, and loses no validity beyond pre-set margins in 21 of 22 comparisons. The order behind the default is task-specific: on calendars it is the earliest time, and shuffling does not broaden answers.
