---
title: "Hybrid Retrieval for Government Scheme Search in English and Marathi"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26514"
tags: ["MahaSBERT", "混合检索", "马拉地语"]
---

# Hybrid Retrieval for Government Scheme Search in English and Marathi

面向马哈拉施特拉政府计划的英马双语检索系统，BM25与句向量等权融合将MRR从0.864提至0.879。

[阅读原文](https://arxiv.org/abs/2611.26514)

## 内容

arXiv:2611.26514v1 Announce Type: cross
Abstract: Retrieving government schemes requires matching citizens' information needs to formal administrative descriptions, often across languages and terminology. We present a bilingual search system for Maharashtra government schemes and public services that combines BM25 retrieval with sentence-embedding similarity through equal-weight score fusion. The system indexes aligned English-Marathi scheme descriptions and supports multilingual, Marathi-focused, and translation-mediated semantic configurations. Evaluation on manually curated bilingual queries compares BM25, dense retrieval, and hybrid retrieval using IndicSBERT and MahaSBERT. BM25 provides a strong baseline with a mean reciprocal rank (MRR) of 0.864. Hybrid retrieval increases MRR to 0.872 with IndicSBERT and 0.879 with MahaSBERT, whereas the corresponding dense-only systems achieve 0.663 and 0.655. MahaSBERT-based fusion also increases precision from 0.781 to 0.808 while matching BM25 recall at 0.946. These results support the complementary use of lexical and semantic signals in this collection, while showing that improvements over a strong lexical baseline are modest and metric-dependent. The study provides an application-focused analysis of hybrid retrieval for bilingual public-service information access.
