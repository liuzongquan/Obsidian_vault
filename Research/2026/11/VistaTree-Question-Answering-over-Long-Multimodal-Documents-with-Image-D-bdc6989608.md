---
title: "VistaTree: Question Answering over Long Multimodal Documents with Image-Derived Summary Trees"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29419"
tags: ["VistaTree", "多模态长文档", "摘要树"]
---

# VistaTree: Question Answering over Long Multimodal Documents with Image-Derived Summary Trees

提出由页面图像构建摘要树的文档问答智能体，在MMLongBench-Doc等评估质量与检索成本。

[阅读原文](https://arxiv.org/abs/2611.29419)

## 内容

arXiv:2611.29419v1 Announce Type: new
Abstract: Answering questions over long multimodal documents requires locating relevant evidence across pages containing text, tables, and figures. When the document exceeds the model's context window, selective retrieval becomes necessary. We introduce VistaTree, a document question-answering agent that builds a summary tree directly from rendered page images. VistaTree segments documents into contiguous page spans, recursively groups them into a topic hierarchy, and refines sibling summaries to distinguish neighboring sections. At query time, the agent uses node summaries to select relevant nodes and reads the corresponding pages, using hierarchical navigation when the full outline exceeds the context budget. Experiments on MMLongBench-Doc and LongDocURL evaluate answer quality and retrieval cost using a locally hosted vision-language model, and quantify the performance gap between global and hierarchical access to the index.
