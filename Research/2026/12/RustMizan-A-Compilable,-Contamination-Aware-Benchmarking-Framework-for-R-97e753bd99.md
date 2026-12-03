---
title: "RustMizan: A Compilable, Contamination-Aware Benchmarking Framework for Rust Vulnerabilities"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.04729"
tags: ["RustMizan", "漏洞基准", "LLM Agent"]
---

# RustMizan: A Compilable, Contamination-Aware Benchmarking Framework for Rust Vulnerabilities

发布可编译、抗污染的Rust漏洞分析基准RustMizan，前沿模型二元分类仅56-65%，行级定位F1约20%。

[阅读原文](https://arxiv.org/abs/2607.04729)

## 内容

arXiv:2607.04729v2 Announce Type: replace-cross
Abstract: LLM agents are increasingly applied to vulnerability analysis, but existing benchmarks have not kept pace. They typically rely on small non-compilable snippets, focus on binary classification (vulnerable or not), and do not account for the risk that publicly-released datasets are part of model training corpora. We introduce RustMizan, a benchmarking framework for Rust vulnerability analysis that addresses these gaps. RustMizan contains compilable code variants at the crate, file, and function levels, with annotations for binary vulnerability detection, CWE classification, and function- and line-level localization. A paired mutation framework produces semantics-preserving code mutants for contamination testing and robustness probing. Across four frontier models in an agentic setup with command-line access, binary classification sits in the 56-65% range and line localization F1 is near 20%. Adversarial cues reduce mean line F1 by about 27%. With low or high reasoning effort, Opus achieves about 40% line F1 on the 95 vulnerable variants. The original models achieve 24-30% on the same subset.
