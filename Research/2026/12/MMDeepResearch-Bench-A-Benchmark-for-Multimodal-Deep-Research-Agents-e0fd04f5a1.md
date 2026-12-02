---
title: "MMDeepResearch-Bench: A Benchmark for Multimodal Deep Research Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.12346"
tags: ["MMDR-Bench", "深度研究智能体", "多模态引用"]
---

# MMDeepResearch-Bench: A Benchmark for Multimodal Deep Research Agents

提出140任务19领域的多模态深度研究基准与FLAE、TRACE、MOSAIC评估流程，评测28个模型暴露引用与多模态接地瓶颈。

[阅读原文](https://arxiv.org/abs/2601.12346)

## 内容

arXiv:2601.12346v2 Announce Type: replace
Abstract: Deep Research Agents (DRAs) generate citation-rich reports via multi-step search and synthesis, yet assessing faithful use of textual and visual evidence in open-ended reports remains challenging. We introduce MMDeepResearch-Bench (MMDR-Bench), a benchmark of 140 researcher-curated tasks across 19 domains, where each task provides an image-text bundle to evaluate multimodal understanding and citation-grounded report generation. Compared to prior setups, MMDR-Bench emphasizes report-style synthesis with explicit evidence use, where models must connect visual artifacts to sourced claims and maintain consistency across narrative, citations, and visual references. We further propose a unified, interpretable evaluation pipeline: Formula-LLM Adaptive Evaluation (FLAE) for report quality, Trustworthy Retrieval-Aligned Citation Evaluation (TRACE) for citation-grounded evidence alignment, and Multimodal Support-Aligned Integrity Check (MOSAIC) for text-visual integrity, each producing fine-grained signals for aggregate failure-mode analysis beyond a single overall score. Experiments across 28 state-of-the-art models and agents reveal systematic trade-offs between generation quality, citation discipline, and multimodal grounding, highlighting that strong prose alone does not guarantee faithful evidence use and that multimodal integrity remains a key bottleneck for deep research agents.
