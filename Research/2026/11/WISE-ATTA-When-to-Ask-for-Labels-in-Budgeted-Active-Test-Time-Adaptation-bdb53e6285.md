---
title: "WISE-ATTA: When to Ask for Labels in Budgeted Active Test-Time Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37687"
tags: ["WISE-ATTA", "测试时适应", "标注预算"]
---

# WISE-ATTA: When to Ask for Labels in Budgeted Active Test-Time Adaptation

提出预算受限的主动测试时适应设定与WISE-ATTA方法，依据在线信号决定何时请求标签，在ImageNet-C/R/K/A上以更少标签取得相当或更好性能。

[阅读原文](https://arxiv.org/abs/2609.37687)

## 内容

arXiv:2609.37687v3 Announce Type: replace
Abstract: Active test-time adaptation (ATTA) improves robustness under distribution shift by updating a deployed model during inference while selectively querying supervision. However, most existing ATTA methods implicitly assume that supervision can be requested for every incoming test batch, which can incur substantial annotation cost over long test streams. In this work, we introduce budgeted ATTA in which labels are available for only a fraction of test batches. This formulation shifts the central challenge from deciding what to label within a batch to deciding when supervision should be applied over time. To address this challenge, we propose a budget-aware approach WISE-ATTA that allocates supervision over the test stream based on lightweight signals computed online, prioritizing periods where supervision is likely to be most useful. When a batch is selected for supervision, we further employ a drift-based sample selection criterion that targets samples exhibiting ongoing, unconverged adaptation dynamics, enabling effective updates from a single labeled example. We evaluate this approach on synthetic corruptions (ImageNet-C) and natural distribution shifts (ImageNet-R/K/A). Across settings, WISE-ATTA achieves competitive or improved performance compared to recent ATTA methods while requiring substantially fewer labels. Overall, we find that the timing of supervision is a key, yet underexplored, aspect of active test-time adaptation. Code: https://github.com/Muhammad-Huzaifaa/WISE-ATTA
