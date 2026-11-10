---
title: "From Search to Signal: Search-Value Credit for Evolutionary Automatic Heuristic Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.39383"
tags: ["SVC", "启发式设计", "进化搜索"]
---

# From Search to Signal: Search-Value Credit for Evolutionary Automatic Heuristic Design

提出搜索价值信用SVC，利用候选保留与复用信息构造奖励，在多个组合优化任务提升搜索性能。

[阅读原文](https://arxiv.org/abs/2609.39383)

## 内容

arXiv:2609.39383v2 Announce Type: replace-cross
Abstract: Large language models generate candidate programs for automatic heuristic design, while evolutionary search evaluates and selects them to guide further generation. Online post-training uses rewards from candidate evaluations to adapt the generator. Retained programs can also guide later generation as parents. This motivates rewards that reflect their reuse opportunities beyond immediate fitness. We propose Search-value credit (SVC), which constructs response-level rewards from actual admission to the retained set and a short-term parent-exposure proxy. Admission determines reward eligibility; the proxy weights eligible responses by reuse opportunities under existing parent-selection rules. Rewards are computed after candidate evaluation, without evaluating descendants. SVC retains the search and learning procedures of the Co-Evolution of Algorithms and Language Model (CALM) framework. Across four combinatorial optimization tasks with the same base model and response budget, SVC achieves the best mean final search performance on three tasks among six conditions. Under identical prompts and parents on traveling salesman and capacitated vehicle routing tasks, SVC-trained generators yield a higher mean proportion of responses whose programs outperform the best prompting parent than those trained with CALM's native reward. These findings support reward construction using search retention and selection information.
