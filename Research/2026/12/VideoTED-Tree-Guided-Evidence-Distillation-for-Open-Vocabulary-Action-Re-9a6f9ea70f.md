---
title: "VideoTED: Tree-Guided Evidence Distillation for Open-Vocabulary Action Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40371"
tags: ["VideoTED", "动作识别", "证据蒸馏"]
---

# VideoTED: Tree-Guided Evidence Distillation for Open-Vocabulary Action Recognition

基于动作树数据集的树引导证据蒸馏，开放词汇动作识别调和均值最高提升10.7%。

[阅读原文](https://arxiv.org/abs/2611.40371)

## 内容

arXiv:2611.40371v1 Announce Type: cross
Abstract: Open-vocabulary action recognition (OVAR) requires grounding sub-actions and their compositional relations in visible evidence to recognize activity categories unseen during task-specific training. However, fine-grained descriptions often identify sub-actions without specifying the visual evidence for their relations, while outcome rewards provide limited guidance on whether these sub-actions and relations are correctly identified. In this work, we introduce ActionTree-97k, a dataset that organizes visible observations, sub-actions, and overall activities into Hierarchical Action Trees with explicit support relations. Building on this dataset, we propose VideoTED, a tree-guided evidence distillation framework for vision-language model post-training. Specifically, Tree-Conditioned Credit Modulation (TCM) uses a self-teacher conditioned on the action tree and activity label to modulate token-level update magnitudes on sampled responses while preserving reward-derived update directions. Reference Trajectory Learning (RTL) provides tree-derived reasoning traces and answers as independent learning targets excluded from group reward and advantage calculations, with more weight assigned when few sampled responses are correct. Across four OVAR benchmarks, VideoTED achieves absolute gains of up to 10.7% in base-novel harmonic mean accuracy over the base MLLM. On four general video-understanding benchmarks, average overall and action-related scores improve by 4.5% and 7.8%, respectively.
