---
title: "Poolwise: Evaluating Reward Models for Selection across Prompts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.31090"
tags: ["Poolwise", "奖励模型", "数据选择"]
---

# Poolwise: Evaluating Reward Models for Selection across Prompts

提出Poolwise协议，按分数跨prompt选择固定比例回复并用外部标签评估，发现prompt均值目标影响选择质量。

[阅读原文](https://arxiv.org/abs/2610.31090)

## 内容

arXiv:2610.31090v2 Announce Type: replace-cross
Abstract: Reward models are used to select training data, but common benchmarks compare responses only within the same prompt. Selecting data across prompts also depends on how scores compare between prompts. We introduce Poolwise, a protocol that selects a fixed fraction of a response pool by score, measures the selected set's quality using external labels, and reports within-prompt ranking separately. In matched experiments on two rating sets and two model sizes, training each prompt's mean score to match its average response rating improves selection over permuted or omitted mean targets in every seed at 30 percent retention. In grouped HelpSteer experiments, the model with the highest within-prompt accuracy selects a lower-rated set than the correct-mean model. Subtracting prompt means estimated from separate reference responses preserves local rankings but lowers selected helpfulness for six open reward models and two closed judges on HelpSteer. Poolwise provides a direct way to compare reward models and score transformations for data selection.
