---
title: "AdaMenu: Query-Adaptive Menus for Decision Models over Large Label Spaces"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19005"
tags: ["AdaMenu", "决策模型", "大标签空间"]
---

# AdaMenu: Query-Adaptive Menus for Decision Models over Large Label Spaces

提出AdaMenu用检索构造查询自适应候选菜单，在最多1016个标签下相比Beam基线提升16.6-34.3个点。

[阅读原文](https://arxiv.org/abs/2611.19005)

## 内容

arXiv:2611.19005v1 Announce Type: cross
Abstract: Decision models such as Jev return probabilities over caller-defined options and are increasingly used for classification. Large label spaces challenge both accuracy and scalability: larger menus can impair decisions, increase input costs, and exceed option limits. Hierarchical classification reduces menu size but introduces serial calls and error propagation. We propose AdaMenu, which builds a compact candidate menu from retrieved labeled examples and makes a single decision-model request. Its candidate labels adapt to the query, and its default setting also adjusts menu size using aggregated retrieval scores. We evaluate AdaMenu with open and closed decision models on four label sets containing up to 1,016 labels. It outperforms TypeSafe's beam-search baseline on all 16 model and label-set pairs where both methods run, improving accuracy by 16.6-34.3 percentage points. Relative to the full menu on the three smaller label sets, accuracy differences range from -0.5 to +7.2 percentage points, while input token usage falls by factors of 3.2-22.9. AdaMenu also runs when option limits exclude the full menu, including settings where the hierarchical baseline is unavailable.
