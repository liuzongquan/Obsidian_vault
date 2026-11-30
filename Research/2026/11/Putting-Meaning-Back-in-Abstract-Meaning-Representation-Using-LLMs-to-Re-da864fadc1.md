---
title: "Putting Meaning Back in Abstract Meaning Representation: Using LLMs to Repair Semantic Errors of AMR Parsers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36601"
tags: ["AMR", "LLM-R", "语义修复"]
---

# Putting Meaning Back in Abstract Meaning Representation: Using LLMs to Repair Semantic Errors of AMR Parsers

提出LLM-Refiner后编辑管线诊断并局部修复AMR解析器语义错误，并引入语义测试协议评估意义保持。

[阅读原文](https://arxiv.org/abs/2611.36601)

## 内容

arXiv:2611.36601v1 Announce Type: new
Abstract: AMR parsers now approach human-level SMATCH scores. Yet state-of-the-art parsers may still omit or distort critical sentence semantics, causing high amounts of local graph overlap that misrepresent global meaning errors. We address this residual semantic gap with our LLM-Refiner (LLM-R), a post-editing pipeline that diagnoses semantic errors in strong parser outputs and applies localized AMR repairs. We introduce a Semantic Test Protocol to better evaluate whether a repaired AMR has preserved a sentence's meaning. On GrAPES dataset, LLM-R improves AMRBart performance by +5.2% in SemBLEU and +16% on the subset that LLM-R repaired. Our analysis also reveals SMATCH understates many meaning-preserving repairs captured by SemBLEU. These results suggest the next frontier of AMR parsing should optimize not only local graph overlaps, but also global semantic overlaps. This can open a potential path to reliable automatic AMR parsers, which could facilitate more symbolic datasets and unblock neuro-symbolic research at scale.
