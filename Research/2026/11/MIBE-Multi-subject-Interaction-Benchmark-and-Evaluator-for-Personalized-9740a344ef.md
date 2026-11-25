---
title: "MIBE: Multi-subject Interaction Benchmark and Evaluator for Personalized Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.01383"
tags: ["MIBE", "多主体个性化生成", "评测器"]
---

# MIBE: Multi-subject Interaction Benchmark and Evaluator for Personalized Image Generation

发布多主体交互基准MIBE，MIE评估器与人类共识总体一致率达0.922，并量化各生成器的主体绑定瓶颈。

[阅读原文](https://arxiv.org/abs/2607.01383)

## 内容

arXiv:2607.01383v2 Announce Type: replace
Abstract: Multi-subject personalized image generation aims to compose multiple distinct reference identities into a coherent scene while preserving their prompt-specified interactions. Existing generators frequently exhibit subject-binding failures as scene complexity scales: omitting requested entities (Existence), blending visual attributes across subjects (Appearance), or misassigning actions and spatial relations (Interaction). Compounding this modeling bottleneck, existing evaluation metrics, which are designed primarily for single-subject similarity or holistic image preference, align only weakly with human judgment on these coupled errors, and several degrade toward random agreement as the number of interacting subjects increases. To address this evaluation gap, we introduce the Multi-subject Interaction Benchmark and Evaluator (MIBE), a unified framework pairing a factorized benchmark (MIB) with a reference-conditioned evaluator (MIE). MIB systematically varies subject count, human-/object-heavy composition, and relation type (non-contact, occlusion, and physical interaction) within a decoupled two-tier data regime: MIB-Silver, a 60K-pair training corpus annotated via a rubric-guided dual-VLM protocol, and MIB-Gold, a 4,020-pair evaluation suite annotated under a double-blind human protocol across six state-of-the-art generators spanning both seen and held-out unseen architectures. Trained exclusively on MIB-Silver with a dual-head objective that jointly predicts pairwise preference rankings and facet-level diagnostics, MIE achieves 0.922 overall pairwise agreement with human consensus on MIB-Gold, including 0.982 on seen generators and 0.884 on held-out unseen generators. Using MIBE for cross-generator diagnosis, we quantify systematic binding bottlenecks across modern generators, providing reproducible benchmark infrastructure and interpretable supervision for future model alignment.
