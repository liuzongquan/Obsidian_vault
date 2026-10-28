---
title: "Can LLMs Reliably Grade Olympiad Proofs? A Study of Mathematical Verification with LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36767"
tags: ["奥数证明", "MABGrader", "USAMO"]
---

# Can LLMs Reliably Grade Olympiad Proofs? A Study of Mathematical Verification with LLMs

构建USAMO 2025人工评分数据集并评估20个模型的证明批改能力，提出MABGrader使加权Kappa提升26.4%。

[阅读原文](https://arxiv.org/abs/2610.36767)

## 内容

arXiv:2610.36767v1 Announce Type: new
Abstract: Large Language Models (LLMs) have made remarkable progress on solving competition-level mathematics, yet their ability to verify natural-language mathematical proofs remains relatively underexplored. This gap is especially pronounced for Olympiad-level proofs, which require meticulous assessment of each claim in a long reasoning chain. Current proof verification thus primarily relies on expert inspection, which is costly to scale. In this paper, we present a systematic study of LLM-based verification in this setting. Specifically, we introduce a human-curated dataset of USAMO 2025 candidate solutions with expert grading, and conduct a broad evaluation of existing LLM verifiers across frontier models. We also propose TROJAN, an iterative self-critique pipeline for generating high-fidelity adversarial proofs at scale. Our comprehensive evaluation covers 20 models spanning seven metrics, two prompt styles, three inference methods, and three prompt templates, showing that state-of-the-art models still leave considerable room for improvement. To narrow this gap, we propose MABGrader, a Multi-Armed Bandit framework that reframes grading as arm selection over the discrete score space. MABGrader outperforms the SOTA ProofGrader by 26.4% in Quadratic Weighted Kappa and reduces grading error by 14%. Code and dataset are available at https://github.com/aziksh-ospanov/TROJAN.
