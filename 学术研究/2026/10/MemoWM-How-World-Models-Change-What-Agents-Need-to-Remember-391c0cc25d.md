---
title: "MemoWM: How World Models Change What Agents Need to Remember"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10778"
tags: ["MemoWM", "世界模型", "Agent记忆"]
---

# MemoWM: How World Models Change What Agents Need to Remember

MemoWM用世界模型预测压缩Agent长期记忆，平均答题准确率42.42%且单条经验存储较MIRIX降低53.9%。

[阅读原文](https://arxiv.org/abs/2610.10778)

## 内容

arXiv:2610.10778v1 Announce Type: cross
Abstract: Long-term agents face growing storage demands as they accumulate experience. World models capture reusable regularities that can reduce the information stored for each experience. We formulate the problem of memory allocation conditioned on a world model and introduce MemoWM, a framework that uses shared predictions to compress retained information and reconstruct omitted content. Its task-aware allocation rule balances the expected impact of reconstruction errors against storage cost, retaining information with downstream value beyond the predictive prior. Across five long-term agent-memory benchmarks, MemoWM achieves 42.42\% average answer accuracy, exceeding the strongest baseline by 2.62 percentage points, while reducing average experience-specific storage by 53.9\% relative to MIRIX, the most storage-efficient baseline. Further analysis shows that stronger world models reduce per-experience storage at comparable task quality. Accounting for model parameters reveals a trade-off between shared model capacity and recurring storage costs, with the capacity that minimizes total storage increasing as more interactions are retained. Our code is available at https://github.com/Feld-maxiu/MemoWM.
