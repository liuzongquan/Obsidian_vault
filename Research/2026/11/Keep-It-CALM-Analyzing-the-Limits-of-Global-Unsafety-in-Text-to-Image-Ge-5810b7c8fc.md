---
title: "Keep It CALM: Analyzing the Limits of Global Unsafety in Text-to-Image Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02300"
tags: ["CALM", "文生图安全", "反事实校正"]
---

# Keep It CALM: Analyzing the Limits of Global Unsafety in Text-to-Image Generation

分析全局不安全子空间覆盖-选择性权衡，提出免训练CALM用提示局部反事实校正抑制不安全内容并保留良性效用。

[阅读原文](https://arxiv.org/abs/2610.02300)

## 内容

arXiv:2610.02300v2 Announce Type: replace
Abstract: Training-free safeguards for text-to-image generation often rely on a reusable safety signal, such as an unsafe direction or global toxic subspace, applied broadly across prompts. We provide a controlled geometric analysis of this global-unsafety assumption and reveal a consistent coverage-selectivity trade-off: compact unsafe subspaces fail to cover heterogeneous unsafe semantics, whereas broader aggregation increasingly distorts safety-adjacent benign prompts. Motivated by this finding, we propose CALM (Counterfactual Adaptive Local Modulation), a training-free safeguard that replaces uniform global removal with prompt-local counterfactual correction. Using matched unsafe-benign anchors, CALM routes each prompt to active unsafe categories, minimally edits only violating token representations toward the safe side, and suppresses positively aligned unsafe residual components. Across broad evaluation, CALM significantly improves unsafe content suppression while preserving benign utility, demonstrating that local counterfactual correction provides a more selective alternative to global unsafe signal removal.
