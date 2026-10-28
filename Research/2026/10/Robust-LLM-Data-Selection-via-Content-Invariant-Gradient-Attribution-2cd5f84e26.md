---
title: "Robust LLM Data Selection via Content-Invariant Gradient Attribution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36755"
tags: ["CIGA", "数据选择", "梯度归因"]
---

# Robust LLM Data Selection via Content-Invariant Gradient Attribution

提出内容不变梯度归因CIGA，筛选对归因重要且对表面形式扰动稳定的层，提升LLM指令数据选择稳定性并降低成本。

[阅读原文](https://arxiv.org/abs/2610.36755)

## 内容

arXiv:2610.36755v1 Announce Type: cross
Abstract: Gradient-based data attribution has become an important tool for high-quality data selection in the instruction fine-tuning of large language models (LLMs), as it estimates the contribution of training examples through their influence on model optimization. However, we find that existing global gradient attribution methods suffer from surface-form bias: minor changes to semantically irrelevant details, such as wording or formatting, can produce highly inconsistent attribution scores even when the underlying content remains unchanged. To address this issue, we propose Content-Invariant Gradient Attribution (CIGA), a robust framework for instruction data selection. CIGA first identifies layers whose gradients are both influential for attribution and stable under semantics-preserving surface-form perturbations, thereby reducing formatting noise in gradient features. It then dynamically fuses these attribution signals with semantic representations of the input, combining optimization-level influence with content-level information. Extensive experiments across multiple benchmarks show that CIGA produces more stable rankings under surface-form perturbations while preserving downstream capabilities and improving average performance. CIGA also reduces attribution cost, offering a robust and efficient approach to data selection for LLM instruction tuning.
