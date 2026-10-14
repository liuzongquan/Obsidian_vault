---
title: "Towards Cost-Efficient Video Dataset Construction with Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16857"
tags: ["视频数据集", "LLM预筛选", "成本效率"]
---

# Towards Cost-Efficient Video Dataset Construction with Large Language Models

用LLM根据元数据预筛选视频，降低下载和标注成本，与人类多数投票比较评估。

[阅读原文](https://arxiv.org/abs/2610.16857)

## 内容

arXiv:2610.16857v1 Announce Type: cross
Abstract: Research on video classification models has witnessed significant growth recently, accompanied by a significant increase in the demand for datasets to train such models. Existing video dataset curation approaches share a common bottleneck: candidate videos must be downloaded before any relevance judgment is made, which results in storage, time and annotation costs. In this work, we present a filtering step, using Large Language Models (LLMs) to pre-screen videos based on their metadata, before actually downloading these videos, thereby saving on these costs. We evaluate the LLMs against a strict human majority vote derived from four independent annotators and validate the reliability of the annotations through inter-annotator agreement analysis (Gwet's AC1). We compare the LLM pre-filter against two no-LLM baselines, namely two keyword heuristics. Via a Leave-One-Rater-Out (LOO) mechanism and an Add-One-Rater-In (AORI), we evaluate the performance of the LLMs as virtual annotators. Finally, we report cost comparisons relative to existing approaches. To ensure reproducability, we made our implementation available on github.
