---
title: "Machine-Readable Operator Manuals over the ISO 11783 Network for Offline, Multilingual LLM Assistance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31863"
tags: ["ISO 11783", "农机手册", "离线RAG"]
---

# Machine-Readable Operator Manuals over the ISO 11783 Network for Offline, Multilingual LLM Assistance

在ISO 11783总线上同步机读操作手册并做本地多语言检索问答，完整手册传输耗时31-89秒。

[阅读原文](https://arxiv.org/abs/2610.31863)

## 内容

arXiv:2610.31863v1 Announce Type: cross
Abstract: If agricultural machinery is to support intelligent, offline assistance, then the system must access technical documentation dynamically. In this paper, the Semantic Synchronization of operator manuals over ISO 11783-based CAN buses is analyzed, defined as the process that brings the local knowledge base of a tractor-side assistant into agreement with the operator manual of the connected implement. Data transfer performance was benchmarked using Markdown, JSON, and XML; various open-weight Large Language Models (LLMs) were also evaluated in cross-lingual query tasks. The automatic evaluation of the answers was validated against four human raters. A complete manual was transferred over a physical ISO 11783 network in 31 to 89 s, depending on format and transport settings, which is comparable to the object pool upload that operators already wait for at the first coupling of an implement. Markdown produced the smallest files, while the question-answering performance was comparable across the three formats for most models. With retrieval-augmented generation, locally run models answered most questions on the English manual correctly, with no advantage of the largest model over 7B and 8B models, but performed worse on the five other language editions. Keyword retrieval failed across languages, whereas semantic retrieval provided the cross-lingual capability. The exchange requires only a new parameter group that uses the existing request and transport mechanisms of ISO 11783, which makes it a candidate for standardization. The study is a proof of concept with inference on PC-grade hardware; deployment on embedded agricultural hardware remains future work.
