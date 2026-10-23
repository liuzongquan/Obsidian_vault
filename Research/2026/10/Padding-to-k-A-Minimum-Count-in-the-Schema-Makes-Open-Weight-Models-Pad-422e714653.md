---
title: "Padding to k: A Minimum Count in the Schema Makes Open-Weight Models Pad Their Extraction Lists"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30997"
tags: ["JSON抽取", "schema最小值", "列表填充"]
---

# Padding to k: A Minimum Count in the Schema Makes Open-Weight Models Pad Their Extraction Lists

预注册实验发现schema中的最小条数被模型当作目标，超出真实条数的列表比例从34.5%升至55.4%且难被检出。

[阅读原文](https://arxiv.org/abs/2610.30997)

## 内容

arXiv:2610.30997v1 Announce Type: new
Abstract: Extraction pipelines ask language models for JSON that follows a schema, and the schema can set a minimum number of list entries. We ask what models do when the document holds fewer items than that minimum. Under a preregistered plan, we test eight open-weight models on 558 real documents from nine annotated datasets, with six more models on hosted services as a reference. Three findings stand out. First, models treat the count as a target: a minimum shown in the schema, but not enforced, raises the share of lists longer than the true count from 34.5% to 55.4%. Second, the padding is hard to catch, because most added entries are real text taken from the document; about half of them pass a check that each entry occurs in the source. Third, common fixes help only partly: a line saying fewer items are fine removes the effect on average but misses more true items, a count in prose ("up to k") also raises over-counting, an "N/A" option under an enforced minimum still leaves half the lists padded, and re-asking with the validation error makes padding far more common. We release the code, answer lists and run records at https://github.com/AbhishekBarali/padding-to-k
