---
title: "AlignMerge - Alignment-Preserving Large Language Model Merging via Fisher-Guided Geometric Constraints"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.16245"
tags: ["AlignMerge", "模型合并", "对齐保持"]
---

# AlignMerge - Alignment-Preserving Large Language Model Merging via Fisher-Guided Geometric Constraints

提出几何感知的模型合并框架AlignMerge，用Fisher图下的对齐子空间约束合并，在五个模型家族上改善对齐指标并匹配或超越最优专家。

[阅读原文](https://arxiv.org/abs/2512.16245)

## 内容

arXiv:2512.16245v2 Announce Type: replace
Abstract: Merging large language models (LLMs) is a practical way to compose capabilities from multiple fine-tuned checkpoints without retraining. Yet standard schemes (linear weight soups, task vectors, and Fisher-weighted averaging) can preserve loss while quietly destroying alignment. We argue that merging is not a numerical trick but a geometry-constrained operation around an already-aligned anchor: fusion must be steered to respect safety geometry, not validated post hoc.
We introduce AlignMerge, a geometry-aware merging framework that makes alignment an explicit invariant. In a local Fisher chart around an instruction-tuned base, we estimate an alignment subspace with projector P\_A and optimize:
L\_AlignMerge = L\_geo + lambda\_align \* L\_align + lambda\_bud \* L\_bud,
where L\_geo keeps the merge close to its experts in Fisher-Rao geometry, L\_align penalizes motion along alignment-sensitive directions, and L\_bud enforces a soft alignment budget. As the alignment functional we use the decoding-invariant Alignment Quality Index (AQI), a latent-space criterion that captures how cleanly aligned and misaligned behaviors separate in representation space.
Across five model families (LLaMA-3 8B, Mistral 7B, Qwen 2, Phi-3.5, Gemma 2), merging safety anchors with task experts, AlignMerge improves alignment metrics (AQI, toxicity, LLM-judge alignment) while matching or exceeding the best expert on instruction-following, reasoning, and helpfulness. It also exhibits smaller alignment-subspace drift and fewer budget violations than Fisher soups, TIES, SafeMerge, and MergeAlign. These results make alignment-preserving merging a first-class design goal and suggest a path to geometry-aware composition of future foundation models.
