---
title: "FutureBench: A Renewable Framework for Evaluating Knowledge-Context Conflict in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23601"
tags: ["FutureBench", "知识上下文冲突", "LLM评测"]
---

# FutureBench: A Renewable Framework for Evaluating Knowledge-Context Conflict in LLMs

提出可更新的知识-上下文冲突评测框架FutureBench，3629个带时间戳问题显示核查加段落优先提示反而提高错误答案采纳率。

[阅读原文](https://arxiv.org/abs/2611.23601)

## 内容

arXiv:2611.23601v2 Announce Type: replace-cross
Abstract: Asking a model to check retrieved text can also tell it which source to trust. We introduce FutureBench, a renewable framework for evaluating knowledge-context conflict using timestamped questions, controlled passage triplets, and no-context probes. Across 3,629 questions and six models, Verify (a prompt combining checking with passage priority) raises false-answer adoption in all five models tested on pre-cutoff events, mainly by displacing answers that were correct under Baseline, which allows both passage evidence and model knowledge. On post-cutoff events, only o4-mini increases adoption (+13.7 percentage points). A four-prompt comparison on 902 post-cutoff questions finds that passage priority without checking raises adoption, while moving to Verify lowers it in all five models. Adversarial-Aware, which warns of misleading passages and prioritizes model knowledge, restores 82.5-98.9% of displaced pre-cutoff answers with under one point of change in true-passage accuracy. FutureBench supports repeated evaluation on fixed cohorts and extension to new events as models change.
