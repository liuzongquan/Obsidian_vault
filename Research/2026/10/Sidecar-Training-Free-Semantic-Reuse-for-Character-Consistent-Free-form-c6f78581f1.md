---
title: "Sidecar: Training-Free Semantic Reuse for Character-Consistent Free-form Visual Storytelling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.27280"
tags: ["Sidecar", "角色一致性", "视觉叙事"]
---

# Sidecar: Training-Free Semantic Reuse for Character-Consistent Free-form Visual Storytelling

提出免训练语义增强模块Sidecar，将初始角色描述注入后续提示以提升视觉叙事一致性。

[阅读原文](https://arxiv.org/abs/2608.27280)

## 内容

arXiv:2608.27280v2 Announce Type: replace
Abstract: Visual storytelling requires generating images that follow a narrative while preserving consistent character identities across frames. In free-form story generation, a character is fully described only when first introduced and is later referred to by a type-level mention or pronoun. Although this setting better reflects natural storytelling, later prompts may omit important identity-related semantics, making character consistency more difficult to maintain. We propose \textbf{Sidecar}, a plug-and-play semantic augmentation module that preserves entity-level information from the initial description and injects the missing semantics into later prompt embeddings. Sidecar requires no additional training and does not modify the architecture of the base diffusion model. Experiments on FreeStoryBench show that Sidecar consistently improves prompt-image alignment and character consistency across multiple SDXL- and FLUX-based baselines, with negligible computational overhead.
