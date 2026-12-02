---
title: "SemanticStress: A Dose-Controlled Benchmark for Visual-Semantic Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01508"
tags: ["SemanticStress", "语义接地", "剂量响应"]
---

# SemanticStress: A Dose-Controlled Benchmark for Visual-Semantic Grounding

提出按矛盾事实数分级的语义压力基准，六个视觉语言模型端点准确率95.9%但相邻剂量准确率仅76.6%。

[阅读原文](https://arxiv.org/abs/2612.01508)

## 内容

arXiv:2612.01508v1 Announce Type: cross
Abstract: Binary image--caption benchmarks reduce each item to one hard-negative decision. We introduce \textbf{SemanticStress} to measure how model decisions change as semantic contradiction accumulates. Its 446 noise-reduced ladders each fix one image and six grounded atomic facts, then construct four captions that contradict exactly 0, 2, 4, or 6 facts while keeping that inventory fixed. Dose therefore specifies the controlled amount of semantic contradiction, not an equal-interval human-difficulty scale. The ladders span object identity, attribute binding, relations, and compositional binding, and were retained from 465 candidates through full-coverage joint consensus review by a five-person panel. We exhaustively evaluate 5,352 counterbalanced ordered caption comparisons per model, separately measuring adjacent-dose sensitivity, endpoint detection, reversal consistency, and strict-chain recovery. Across six generative vision--language models, endpoint accuracy substantially overstates graded sensitivity: the strongest model reaches 95.9\% preserve--high accuracy, compared with 77.5\% item-weighted and 76.6\% factor-macro adjacent accuracy. Under separate label-preserving donor-image controls, Qwen's aligned-minus-control contrast grows from 20.2 points at dose gap 2 to 28.0 points at gap 6; CLIP and SigLIP2 show no supported advantage, while BLIP exhibits factor-specific gains under its score-based protocol. SemanticStress exposes graded semantic dose--response across models and factors beyond single positive--negative comparisons. Benchmark metadata, evaluation code, and a reproducibility manual are available on \href{https://github.com/HaoranZhao2000/SemanticStress}{https://github.com/HaoranZhao2000/SemanticStress} without redistributing upstream image bytes.
