---
title: "J-tau: A Fully Localized Japanese Benchmark for Tool-Agent-User Interaction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19638"
tags: ["J-tau", "日语Agent基准", "tau-bench本地化"]
---

# J-tau: A Fully Localized Japanese Benchmark for Tool-Agent-User Interaction

发布首个公开日语工具使用Agent基准J-tau，经机器翻译、实体适配与人工审校本地化tau-bench，并修正原基准的无效任务与分数聚合错误。

[阅读原文](https://arxiv.org/abs/2610.19638)

## 内容

arXiv:2610.19638v1 Announce Type: new
Abstract: We present J-tau, the first publicly available Japanese benchmark for evaluating tool-using LLM agents in interactive customer-support scenarios. While tau-bench is widely used to evaluate LLM agents, it is English-centric and cannot evaluate agents in other languages. Existing multilingual extensions offer no public Japanese version and rely primarily on machine translation, leaving locale-specific entities such as addresses and currencies inconsistent with the target region. To enable reliable evaluation in Japanese, we carefully localize tau-bench through machine translation, entity adaptation, and human review. During this process, we also uncover and fix two flaws in the original tau-bench: invalid tasks and a score aggregation error that inflates certain models' results. Experiments show that J-tau yields fewer evaluation errors than a naively machine-translated counterpart and that our fixes resolve both flaws.
