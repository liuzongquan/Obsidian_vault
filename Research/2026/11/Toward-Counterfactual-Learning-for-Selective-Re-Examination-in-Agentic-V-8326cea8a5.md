---
title: "Toward Counterfactual Learning for Selective Re-Examination in Agentic Visual Search"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00848"
tags: ["CARE", "ReSee基准", "视觉搜索"]
---

# Toward Counterfactual Learning for Selective Re-Examination in Agentic Visual Search

论文提出ReSee基准与CARE方法，用反事实优势强化学习监督视觉搜索中是否值得再次观察，多骨干上准确率与决策选择性优于GRPO。

[阅读原文](https://arxiv.org/abs/2611.00848)

## 内容

arXiv:2611.00848v1 Announce Type: new
Abstract: Visual search over high-resolution images requires a vision-language model (VLM) not only to determine where to inspect, but also whether another observation is warranted before committing to an answer. Existing prompting, demonstrations, and outcome-based reinforcement learning can encourage re-examination, yet do not directly supervise whether it is beneficial at a particular search state. We introduce ReSee, a benchmark of re-examination decisions comprising 3,227 visual-search trajectories and 8,827 explicit commit-or-re-examine decisions, with counterfactual adjudication that distinguishes states where additional inspection is warranted from those where commitment is preferable. Building on this formulation, we propose CARE (Counterfactual Advantage for Re-Examination), a decision-level reinforcement learning method that compares paired continuations under commit and re-examine verdicts from the same search state. Their cost-aware return difference estimates the counterfactual value of an additional observation and is assigned only to the corresponding verdict tokens, providing localized credit for whether search should continue. Experiments expose limited re-examination selectivity in existing VLMs and show that CARE significantly improves accuracy and decision selectivity over GRPO across two backbones, with higher accuracy and fewer visual requests on six unseen OOD benchmarks.
