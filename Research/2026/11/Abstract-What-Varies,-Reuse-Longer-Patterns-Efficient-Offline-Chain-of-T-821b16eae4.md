---
title: "Abstract What Varies, Reuse Longer Patterns: Efficient Offline Chain-of-Thought Compression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27710"
tags: ["CRAFT", "CoT压缩", "表达式模板"]
---

# Abstract What Varies, Reuse Longer Patterns: Efficient Offline Chain-of-Thought Compression

论文提出CRAFT，将问题细节抽象为槽位以复用部分词化表达式模板，重写方案将压缩预算中位数降低90.7%而准确率仅降1.21个百分点。

[阅读原文](https://arxiv.org/abs/2611.27710)

## 内容

arXiv:2611.27710v1 Announce Type: new
Abstract: Offline chain-of-thought (CoT) compression creates shorter supervision for efficient reasoning, but per-example compressors repeatedly process similar expressions across traces, wasting compressor budget. Methods that reuse identical text across examples miss longer shared expressions when names, numbers, or formulas change from one question to another. We introduce CRAFT, which abstracts problem-specific details into slots to uncover partially lexicalized expression templates (PLETs) and clusters wording variants into families. Compressing each family representative once yields shared deletion or rewriting edits, which are applied with each occurrence's own details to construct compact, ordinary-text training targets. Compared with per-example rewriting, CRAFT Rewrite reduces weighted compressor budgets by a median 90.7% with a median accuracy loss of 1.21 percentage points, while generating shorter reasoning. Against cross-sample encoding, it shortens reasoning across all eight model-dataset settings by 25.3% on average and improves accuracy in five.
