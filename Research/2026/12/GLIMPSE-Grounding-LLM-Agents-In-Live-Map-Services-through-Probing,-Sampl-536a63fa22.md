---
title: "GLIMPSE: Grounding LLM Agents In Live Map Services through Probing, Sampling, and Execution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00323"
tags: ["GLIMPSE", "地图服务", "ArcGIS"]
---

# GLIMPSE: Grounding LLM Agents In Live Map Services through Probing, Sampling, and Execution

提出GLIMPSE，让LLM Agent探查在线地图服务schema并采样取值，执行准确率86.7%-88.8%。

[阅读原文](https://arxiv.org/abs/2612.00323)

## 内容

arXiv:2612.00323v1 Announce Type: new
Abstract: Public map services change over time, and their catalog descriptions often omit the field names and values needed to answer a spatial question. We present GLIMPSE, a system in which large language model agents search a catalog of 730 ArcGIS layers, inspect live schemas, sample stored values, and test filters. A deterministic verifier guides revisions to each spatial query plan. We evaluate GLIMPSE on GeoPlan-Bench, a benchmark of 291 requests, including 255 generated from executed reference plans. On the 286 answerable requests, GLIMPSE achieves execution accuracy ranging from 86.7 to 88.8 percent. A single-pass retrieval-augmented generation baseline achieves 11.2 percent with its original model and 26.6 percent with gpt-5.5. With the same model and dense retriever, accuracy rises from 26.6 to 88.8 percent when agents can inspect and query the services. By contrast, verifier feedback without tools does not significantly improve the original baseline. Removing value sampling reduces accuracy from 87.4 to 72.7 percent for gpt-5.4-mini. On this benchmark, checking what a service actually stores is more useful than revising a plan from error feedback alone.
