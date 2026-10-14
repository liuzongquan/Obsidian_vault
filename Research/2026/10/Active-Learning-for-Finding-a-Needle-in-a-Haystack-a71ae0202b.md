---
title: "Active Learning for Finding a Needle in a Haystack"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15165"
tags: ["主动学习", "稀有类检索", "子群召回"]
---

# Active Learning for Finding a Needle in a Haystack

评估主动学习纠正初始集偏置的能力，判别式主动学习可召回55%遗漏子群。

[阅读原文](https://arxiv.org/abs/2610.15165)

## 内容

arXiv:2610.15165v1 Announce Type: new
Abstract: Training a classifier to find a rare class of documents, such as hate speech directed at a particular religious group, requires labelled examples that are expensive to obtain when the class makes up only a small fraction of a corpus. Active learning reduces this cost, but it must start from an initial labelled set that contains examples of the target class. Random sampling cannot supply these at reasonable cost, so they must be selected in some other way, such as keyword search, and any such selection biases the initial set towards part of the target class. We evaluate whether active learning can correct this bias. On AG News and Measuring Hate Speech, at a prevalence of around 1%, we compare random sampling with eight active learning strategies, starting from initial sets that cover or omit known subgroups of the target class, and measure recall on the omitted subgroups as well as F1. On AG News, almost every strategy recovers the omitted subgroup. On Measuring Hate Speech, uncertainty-based strategies recover less of the omitted subgroups than random sampling, whereas discriminative active learning recovers 55% of them without a significant loss of F1. Aggregate metrics conceal these differences.
