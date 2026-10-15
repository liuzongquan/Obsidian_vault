---
title: "TADDLE: A Tool-Augmented Agent for Detecting Deficient LLM-Generated Peer Reviews"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.26911"
tags: ["TADDLE", "LLM审稿缺陷", "ICLR 2025"]
---

# TADDLE: A Tool-Augmented Agent for Detecting Deficient LLM-Generated Peer Reviews

提出TADDLE工具增强智能体检测LLM生成审稿缺陷，并发布1800条ICLR 2025审稿专家标注基准。

[阅读原文](https://arxiv.org/abs/2605.26911)

## 内容

arXiv:2605.26911v2 Announce Type: replace
Abstract: LLM-generated peer reviews are increasingly common at major venues, yet their deficiencies are hard to detect because they are uniformly fluent and well-structured. Existing work either classifies authorship without judging quality, or scores quality with features designed for human-written reviews; no prior system detects deficiencies in LLM-generated reviews at the level of individual defect types. To bridge the gap, we introduce TADDLE, a Tool-Augmented Agent for Detecting Deficient LLM-Generated Peer Reviews, together with the first expert-annotated benchmark for this task. Our benchmark comprises 1,800 reviews on 50 ICLR 2025 papers, multi-label-annotated by 18 domain experts against a taxonomy of six defect categories (plus a non-deficient label). TADDLE decomposes detection into four specialized analysis tools -- Verify, Correct, Complete, and Transform -- orchestrated by an agent; an integrator synthesizes their outputs into binary and multi-label classifications via two-stage semi-supervised learning. Experiments show that TADDLE performs strongly on binary detection and the multi-label classification task. We release the benchmark and code at https://github.com/AquariusAQ/TADDLE.
