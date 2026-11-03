---
title: "Output-Aware Block Influence: Jacobian-Lens Weighting for Depth Pruning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00015"
tags: ["深度剪枝", "J-Lens", "块影响力"]
---

# Output-Aware Block Influence: Jacobian-Lens Weighting for Depth Pruning

提出J-BI用雅可比透镜加权块影响力指导深度剪枝，剪枝后准确率最多提升19点。

[阅读原文](https://arxiv.org/abs/2611.00015)

## 内容

arXiv:2611.00015v1 Announce Type: cross
Abstract: Depth pruning removes entire transformer blocks and therefore depends on a reliable criterion for identifying which blocks can be removed. Block Influence (BI) ranks blocks by how minimally they rotate the hidden state. However, local redundancy does not necessarily imply downstream irrelevance. We address this limitation using the Jacobian Lens (J-Lens) neural artifact, a map transporting perturbations at a layer to the final residual stream. At a common sparsity level, pruning scores applying J-Lens transportation to $BI$, what we call $J-BI$, were found to improve post-pruning accuracy by up to 19 points over $BI$ while reducing damage to perplexity for Qwen3-8B, Llama-3.1-8B-IT, and Gemma-3-12B-IT. We also perform a single-block ablation study and use J-Lens probing to explain why the proposed scores improved performance.
