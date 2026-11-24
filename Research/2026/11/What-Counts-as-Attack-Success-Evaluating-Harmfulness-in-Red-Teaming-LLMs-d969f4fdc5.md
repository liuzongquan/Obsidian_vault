---
title: "What Counts as Attack Success? Evaluating Harmfulness in Red Teaming LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28038"
tags: ["红队测试", "有害性评估", "攻击成功"]
---

# What Counts as Attack Success? Evaluating Harmfulness in Red Teaming LLMs

综述76篇红队论文，发现有害性标准不一致会导致同一回答被不同评估器判为不同结果。

[阅读原文](https://arxiv.org/abs/2611.28038)

## 内容

arXiv:2611.28038v1 Announce Type: cross
Abstract: Judging whether a model response is harmful requires contextual and normative choices, yet red-teaming studies often delegate this judgment to automated evaluators. We examine how harmfulness criteria are specified in red-teaming research and how they carry through to reported results. Reviewing 76 papers, we find that many adopt their criteria from prior datasets, classifiers, or judge prompts rather than defining harmfulness themselves. Applying evaluators from these papers to identical outputs, we find that they can reach different judgments on the same response, which can change conclusions when comparing models. These differences arise partly because evaluators draw the boundary of harm in different places: some count any response that does not refuse, while others count only output that could plausibly cause harm. We argue that red-teaming studies should state their harmfulness criteria and report how they chose and validated their evaluators to support more reliable measurement and interpretation.
