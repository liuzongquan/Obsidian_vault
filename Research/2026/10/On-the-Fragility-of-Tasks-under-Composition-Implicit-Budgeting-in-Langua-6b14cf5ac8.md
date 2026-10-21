---
title: "On the Fragility of Tasks under Composition: Implicit Budgeting in Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27190"
tags: ["任务组合", "隐式预算", "token节省43%"]
---

# On the Fragility of Tasks under Composition: Implicit Budgeting in Language Models

发现模型组合多任务时每任务分配token骤减导致错误增加，按脆弱性分组可省43%token并保持准确率。

[阅读原文](https://arxiv.org/abs/2610.27190)

## 内容

arXiv:2610.27190v1 Announce Type: cross
Abstract: Modern language models are increasingly asked to handle several tasks within a single prompt. Doing so requires solving each task correctly while integrating the resulting answers into a coherent response. In this paper, we identify a fundamental limitation in this process, where models make substantially more errors when tasks are composed, even when they can solve every constituent task reliably in isolation. This degradation cannot be fully explained by the accumulation of independent errors. Across both open-weight models and the frontier model Claude Opus 5, our findings instead point to an implicit thinking budget underlying this effect. In particular, under composition, models use substantially fewer tokens per task than in isolation, even when the full sequence remains well within the context window. Tasks that require longer solution traces in isolation are consequently more $\textit{fragile}$ under composition, i.e., models make more errors on prompts containing these tasks. In isolation, non-fragile tasks receive more reasoning than they need and waste compute. However, by grouping tasks according to their fragility, the implicit budgeting can be manipulated to reduce token usage by $43$\% across a range of math and linguistic tasks while also preserving accuracy.
