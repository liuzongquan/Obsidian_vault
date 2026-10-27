---
title: "PreciseEdit: Strong Yet Stable Semantic Transport for One-Step Image Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23535"
tags: ["PreciseEdit", "一步图像编辑", "双噪声尺度"]
---

# PreciseEdit: Strong Yet Stable Semantic Transport for One-Step Image Editing

PreciseEdit免训练免反演实现一步编辑，通过双噪声尺度分解区分方向一致性与空间结构，PIE-Bench达SOTA。

[阅读原文](https://arxiv.org/abs/2610.23535)

## 内容

arXiv:2610.23535v2 Announce Type: replace
Abstract: Recent one-step text-to-image (T2I) models enable efficient image synthesis, opening up new possibilities for interactive Web-based image editing. However, existing one-step editing methods often construct a global transport field through simple vector operations between conditional predictions. While such strong transport can effectively drive the image toward the target semantics, it may be released along unreliable directions or over non-edited regions, leading to structural distortions within the editing region and background drift elsewhere. More importantly, stabilizing the editing process through global smoothing or uniformly weakening the transport field often makes large semantic changes overly conservative. In this work, we revisit one-step image editing from the perspective of the tension between semantic strength and transport stability, and identify a key insight: strong semantic transport is not inherently unstable. What matters is whether it is applied along reliable directions and at reliable spatial locations. Motivated by this insight, we introduce PreciseEdit, a model-agnostic, training-free and inversion-free one-step editing framework that strengthens target-semantic alignment while preserving background fidelity and structural consistency. We further propose a dual-noise-scale role decomposition strategy: a higher-noise scale produces the strong target-directed transport used for actual editing, whereas a lower-noise scale jointly serves as a probe for directional agreement and spatial structure. Extensive experiments on PIE-Bench demonstrate that PreciseEdit achieves state-of-the-art performance and effectiveness on various editing tasks.
