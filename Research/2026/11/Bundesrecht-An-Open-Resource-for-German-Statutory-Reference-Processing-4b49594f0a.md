---
title: "Bundesrecht: An Open Resource for German Statutory Reference Processing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 66
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.31338"
tags: ["德国法条", "引用解析", "开放资源"]
---

# Bundesrecht: An Open Resource for German Statutory Reference Processing

发布德国法条引用处理开源资源bundesrecht，含解析规范化库与保留层级结构的法规语料。

[阅读原文](https://arxiv.org/abs/2605.31338)

## 内容

arXiv:2605.31338v2 Announce Type: replace
Abstract: Statutory references are central to legal language understanding, but are difficult to process automatically, as they appear in compact, variable forms, may combine multiple targets, and often point to lower-level units. Existing systems for German focus either on parsing references from legal documents or accessing statutory text once citations are explicit. This paper introduces bundesrecht, an open resource for German statutory reference processing, consisting of a software library and a structured corpus of German federal law. The library parses, normalizes, and resolves German statutory references, mapping raw citation strings to structured objects, expanding compact references, and linking them to statutory provisions. The dataset preserves the internal hierarchy of statutes from laws to fine-granular subclauses. We evaluate the parser and normalizer on 2,944 annotated German legal references using strict exact-match and micro-averaged information extraction metrics, and compare against existing systems, achieving the highest per-field F1. We manually verify resolution against the official statutory text, and show that canonical reference deduplication groups citation surface variants far more reliably than string matching. bundesrecht is the first open resource covering German statutory reference processing end-to-end, from raw citation string to resolved statutory provision, and is available on PyPI.
