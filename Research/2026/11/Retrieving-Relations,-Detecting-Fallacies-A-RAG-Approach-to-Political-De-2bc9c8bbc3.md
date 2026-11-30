---
title: "Retrieving Relations, Detecting Fallacies: A RAG Approach to Political Debate Analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.27471"
tags: ["RAG", "谬误检测", "论证关系"]
---

# Retrieving Relations, Detecting Fallacies: A RAG Approach to Political Debate Analysis

提出以支持/攻击论证关系引导检索的RAG方法用于政治辩论谬误检测，在ElecDeb60to20上谬误检测Macro F1最高0.864、分类最高0.725。

[阅读原文](https://arxiv.org/abs/2608.27471)

## 内容

arXiv:2608.27471v2 Announce Type: replace
Abstract: Fallacies are arguments that employ invalid reasoning, making their automatic detection critical in sensitive contexts such as high-stakes political debates, where public opinion is shaped. Spotting a fallacious argument requires contextual knowledge beyond its pure surface text. This entails world knowledge pertaining to the subject matter under discussion, as well as knowledge of the relationships that exist between arguments within the argumentative discourse. Prior work on fallacy analysis has shown that argumentative discourse structure can beneficially improve classification performance. However, such structure is typically encoded only as static classifier features, limiting its flexibility. Building on this intuition while addressing this limitation, we introduce a guided retrieval-augmented methodology for fallacy detection and classification that leverages argumentative relations of support and attack to dynamically steer the extraction of relevant documents. We evaluate our approach on the ElecDeb60to20 benchmark across 42 retrieval configurations and 14 models, performing retrieval over a 15GB knowledge base of collected political-related documents. Our approach improves Macro F1 up to 0.864 for fallacy detection and up to 0.725 for classification over non-retrieval baselines. These results show that incorporating external knowledge significantly enhances fallacy detection and classification when retrieval is argumentatively guided.
