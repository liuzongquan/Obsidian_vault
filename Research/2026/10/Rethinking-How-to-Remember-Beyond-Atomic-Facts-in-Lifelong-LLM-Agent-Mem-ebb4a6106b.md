---
title: "Rethinking How to Remember: Beyond Atomic Facts in Lifelong LLM Agent Memory"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.19952"
tags: ["TriMem", "智能体记忆", "多粒度表示"]
---

# Rethinking How to Remember: Beyond Atomic Facts in Lifelong LLM Agent Memory

提出TriMem，同时保留原始对话、原子事实与合成画像三种记忆粒度，并用TextGrad优化提示，在LoCoMo等基准上优于基线。

[阅读原文](https://arxiv.org/abs/2605.19952)

## 内容

arXiv:2605.19952v2 Announce Type: replace
Abstract: To enable reliable long-term interaction, LLM agents require a memory system that can faithfully store, efficiently retrieve, and deeply reason over accumulated dialogue history. Most existing methods adopt an extracted fact based paradigm: handcrafted static prompts compress raw dialogues into atomic facts, which are then stored, matched, and injected into downstream reasoning. Nevertheless, such fact-centric designs inevitably discard fine-grained details in original dialogues and fail to support deep reasoning over scattered isolated facts. Moreover, static prompts cannot maintain consistent extraction granularity across diverse dialogue styles. To address these limitations, we propose TriMem, which maintains three coexisting representation granularities, including raw dialogue segments anchored by source identifiers for storage fidelity, extracted atomic facts for efficient memory retrieval, synthesized profiles that aggregate dispersed facts into holistic semantic understanding for deep reasoning. We further adopt TextGrad-based prompt optimization, which iteratively refines extraction and profiling prompts via response quality feedback, achieving lifelong evolution without any parameter updating. Extensive experiments on LoCoMo and PerLTQA across multiple LLM backbones demonstrate that TriMem consistently outperforms strong memory baselines. The code is available at https://TMLR-TriMem.github.io .
