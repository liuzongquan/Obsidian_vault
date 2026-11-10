---
title: "Restoring General and Improving Domain-Specific Safety in Fine-Tuned LLMs Without Retraining"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10279"
tags: ["SPECTRA", "拒绝行为", "免训练"]
---

# Restoring General and Improving Domain-Specific Safety in Fine-Tuned LLMs Without Retraining

SPECTRA无需重训练，通过权重级低秩更新恢复微调模型的拒绝行为。

[阅读原文](https://arxiv.org/abs/2611.10279)

## 内容

arXiv:2611.10279v1 Announce Type: new
Abstract: Safety-aligned language models are known to suffer degradation in refusal behavior following domain-specific fine-tuning, even when the fine-tuning data is entirely benign. The predominant mitigation strategy, preference optimization on the fine-tuned model, is computationally expensive and requires domain-specific preference data that is often unavailable in practice. We propose SPECTRA, a training-free, weight-level method that restores refusal behavior by transferring the base model's refusal direction into the fine-tuned model's weights via an activation-aware, low-rank update, requiring no gradient-based optimization or domain-specific safety data. The low-rank design restricts the intervention to the subspace most causally active on harmful inputs, leaving benign behavior largely undisturbed by construction. Empirically, SPECTRA substantially improves refusal behavior across a comprehensive safety evaluation, while preserving general coherence, domain-specific knowledge, and producing negligible change in false refusal rates.
