---
title: "Beyond Ideological Similarity: Theme and Tone Supervision for Political Text Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39049"
tags: ["政治文本", "主题监督", "语气监督"]
---

# Beyond Ideological Similarity: Theme and Tone Supervision for Political Text Classification

研究主题与语气监督对政治文本分类的影响，发现不同辅助目标改善不同任务并改变不同错误方向，无统一最优。

[阅读原文](https://arxiv.org/abs/2611.39049)

## 内容

arXiv:2611.39049v1 Announce Type: cross
Abstract: Political-text classifiers support research on ideology, stance, and media bias, yet a high average score can hide errors that reverse a position or systematically erase and attribute bias. We test whether supervision from semantic themes and net evaluative tone changes a RoBERTa representation trained with ideology triplet loss and masked language modeling. Across facet-level ideology, sentence-level media bias, and target-conditioned stance, no auxiliary objective dominates. Instead, theme, tone, and joint supervision help different tasks and alter different error directions. For example, joint supervision lowers lexical-bias erasure at The New York Times from 52.7% to 36.9%, but raises Against-to-Favor stance reversals from 12.8% to 15.2%. These effects change when auxiliary labels cover only part of the pre-training corpus. Metalinguistic supervision is therefore a design choice, not a universal upgrade: researchers should test which signal matches the construct and error costs of the intended analysis.
