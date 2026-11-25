---
title: "Do Latent World Models Really Select the Right Actions?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.05461"
tags: ["潜在世界模型", "动作选择", "JEPA-WM"]
---

# Do Latent World Models Really Select the Right Actions?

分析JEPA-WM与DINO-WM的评分与真实执行结果，发现评分有信息但不可靠，规划成功依赖更宽搜索与重规划。

[阅读原文](https://arxiv.org/abs/2609.05461)

## 内容

arXiv:2609.05461v2 Announce Type: replace
Abstract: This paper shows that the planning success of a latent world model does not reveal how well its score selects actions. Latent world models score candidate action sequences by the distance between their predicted embeddings and the embedding of a goal image, and their strong planning results are naturally read as evidence that this score picks good actions. Our study is simple: we take two released models, JEPA-WM and DINO-WM, execute the action sequences their planners consider, and compare what the score prefers with what actually happens. We make two observations. First, the score is informative but unreliable: it picks better actions than chance, yet it often passes over a successful sequence that the search has already found. Second, planning still succeeds, helped by a wider search and by replanning from new observations. With the released search budget, PointMaze planning succeeds in 91% of episodes, yet the top-scored candidate at the end of a search is no more likely to succeed than a random one. These observations suggest that the score should be measured directly, next to the success rate.
