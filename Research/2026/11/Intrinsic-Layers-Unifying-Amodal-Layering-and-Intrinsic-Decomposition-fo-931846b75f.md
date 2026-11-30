---
title: "Intrinsic Layers: Unifying Amodal Layering and Intrinsic Decomposition for Object Editing and Cross-Scene Reinsertion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37846"
tags: ["IntrinsicLayers", "本征分解", "非模态分层"]
---

# Intrinsic Layers: Unifying Amodal Layering and Intrinsic Decomposition for Object Editing and Cross-Scene Reinsertion

提出IntrinsicLayers与IntrinsicInsert，联合非模态分层与本征分解，支持物体编辑和跨场景重插入。

[阅读原文](https://arxiv.org/abs/2611.37846)

## 内容

arXiv:2611.37846v1 Announce Type: new
Abstract: Extracting editable object assets from a single image requires completing occluded regions, disentangling intrinsic properties, and removing object-induced background effects. Existing layering methods retain environment-dependent appearance, while inverse rendering typically estimates visible-surface attributes without completing occluded object regions. To address these limitations, we introduce IntrinsicPairs, a Blender-rendered dataset pairing object-present and object-absent scenes with amodal intrinsic annotations. We propose IntrinsicLayers, a shared diffusion Transformer with material query conditioning that jointly recovers foreground, background, and complete intrinsic layers, including attributes of occluded object regions. The companion IntrinsicInsert model synthesizes edited assets in target backgrounds and is frozen to provide insertion-response supervision during extraction training. It handles transparent and emissive object interactions without explicit target-scene geometry or lighting, which conventional rendering of 2.5D assets typically requires. Experiments demonstrate physically plausible amodal foreground completion, object removal, and intrinsic decomposition for material editing and cross-scene reinsertion.
Project page: https://cr-1201.github.io/IntrinsicLayers/
