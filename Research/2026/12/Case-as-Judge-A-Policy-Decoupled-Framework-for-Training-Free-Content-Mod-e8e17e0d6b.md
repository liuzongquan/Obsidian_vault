---
title: "Case as Judge: A Policy-Decoupled Framework for Training-Free Content Moderation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11812"
tags: ["CaseLaw", "内容审核", "先例检索"]
---

# Case as Judge: A Policy-Decoupled Framework for Training-Free Content Moderation

提出CaseLaw免训练内容审核框架，以先例检索投票实现策略解耦，MFO-RedNotes精确率/召回达86.8%/90.1%。

[阅读原文](https://arxiv.org/abs/2611.11812)

## 内容

arXiv:2611.11812v2 Announce Type: replace
Abstract: Content moderation is inherently policy-dependent: moderation boundaries are often subtle, subjective, and frequently updated, while conventional rule based or fine-tuning based systems require costly rule rewriting, model retraining, or system redeployment. We propose CaseLaw, a policy-decoupled and training-free framework for adaptive content moderation. CaseLaw reformulates moderation as precedent-based retrieval and voting, where multimodal content is transformed into evidence-preserved structured semantics, embedded into a stable semantic space, and classified by thresholded voting over retrieved precedent labels. We train NoteCap on a large-scale corpus of structurally annotated notes to ensure consistent semantic extraction and freeze it during subsequent policy adaptation, which requires no additional training. Policy adaptation is achieved by updating the semantic case library, including case labels and mappings, without retraining models or modifying prompts. To evaluate CaseLaw, we construct MFO-RedNotes, a benchmark for the male-female opposition risk domain. We additionally provide a five category CoPro comparison. Experiments show that CaseLaw consistently outperforms competing baselines in both precision and recall across policy-dependent risk levels and broader safety categories, with category-wise precision/recall reaching up to 86.8%/90.1% on MFO-RedNotes across both policy settings and 94.5%/92.3% on CoPro. Our work highlights the potential of precedent-based reasoning for policy adaptive content moderation and offers a practical direction toward more stable, transparent, and training-free moderation systems. MFO-Datasets is available at https://huggingface.co/datasets/luqi4/MFO-Datasets.
