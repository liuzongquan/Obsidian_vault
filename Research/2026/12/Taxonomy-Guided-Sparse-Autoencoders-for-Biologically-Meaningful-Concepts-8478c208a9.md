---
title: "Taxonomy-Guided Sparse Autoencoders for Biologically Meaningful Concepts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04671"
tags: ["稀疏自编码器", "分类学弱监督", "GroupTopK"]
---

# Taxonomy-Guided Sparse Autoencoders for Biologically Meaningful Concepts

提出GroupTopK激活函数以分类学弱监督引导SAE，学习更多类群相关潜变量，长尾类提升明显。

[阅读原文](https://arxiv.org/abs/2612.04671)

## 内容

arXiv:2612.04671v1 Announce Type: new
Abstract: Biological traits provide a common basis for comparing organisms and understanding evolutionary and ecological relationships among Earth's millions of species. Yet extracting and characterizing these traits requires extensive expert effort. We investigate sparse autoencoders (SAEs) as a scalable approach to identifying candidate traits without predefined trait annotations. We find that conventional SAEs can learn inconsistent concepts and favor frequent or background patterns, leaving potentially informative traits poorly captured. We therefore propose to incorporate taxonomy as weak supervision to guide SAE training---taxonomy suggests which organisms should share concepts without prescribing what those concepts must represent. We implement this idea through GroupTopK, an activation function that encourages the learning of group-specific concepts. Applied to multiple SAE variants on iNaturalist 2021 animal images, GroupTopK learns substantially more taxon-associated latents than existing activation functions, especially for long-tail taxa. Experiments on non-living ImageNet categories further demonstrate GroupTopK's applicability to guiding SAE learning beyond biology.
