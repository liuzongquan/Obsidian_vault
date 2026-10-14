---
title: "The record is part of the task: matched-record evaluation of text classifiers across maintenance, safety and recall reporting"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.16267"
tags: ["文本分类", "记录匹配", "评估方法"]
---

# The record is part of the task: matched-record evaluation of text classifiers across maintenance, safety and recall reporting

在GE航空、NASA ASRS与NHTSA召回三类系统中比较同一案例的不同记录，发现记录选择对分类评测影响显著。

[阅读原文](https://arxiv.org/abs/2609.16267)

## 内容

arXiv:2609.16267v2 Announce Type: replace-cross
Abstract: Many operational cases are documented more than once, at different workflow stages and for different purposes, yet model evaluations normally select one of these records before model comparison begins. We treat that selection as part of the evaluation and compare matched records of the same cases under fixed labels and splits in three systems: GE Aerospace repair events, NASA ASRS safety reports and NHTSA vehicle recalls. The design fixes, for any decision a classifier would support, the records that existed and could be read when it was taken, and compares them retrospectively, as written. Across the three GE fields, for events whose label comes from parts transactions independently of the narratives, held-out macro-F1 ranged from 0.33 to 0.91. A difference of 0.46 separated the customer report, written before shop work, from the technician report, written after diagnosis but before the transaction that generates the label. That difference is substantially larger than the representation and architecture differences tested on the same events. The public systems showed different patterns: the NHTSA defect summary remained strongest under every model family tested, whereas the ASRS analyst synopsis outperformed the reporter narrative under learned sequence models but not under lexical baselines. Secondary analyses showed that some model comparisons were also record-dependent. Evaluations should be run on the information available at the intended decision point and should report how both the record and the label were produced.
