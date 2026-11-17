---
title: "Two-Stage Prompt Learning: A Unified Framework for Person ReID without Clothing Hypothesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19939"
tags: ["TSPL", "行人重识别", "提示学习"]
---

# Two-Stage Prompt Learning: A Unified Framework for Person ReID without Clothing Hypothesis

TSPL用两阶段提示学习解耦服装与身份，并适配同服装、换服装和未知场景的行人重识别。

[阅读原文](https://arxiv.org/abs/2611.19939)

## 内容

arXiv:2611.19939v1 Announce Type: new
Abstract: Person re-identification (ReID) in real-world scenarios involves three clothes conditions: the same clothes (SC), changed clothes (CC), and the unknown (GEN) scenario where clothes changes are not specified. Existing methods typically train separate SC- or CC-specific models, which limits generalization across all conditions. Meanwhile, pre-trained visual-language models (VLMs) such as CLIP have shown strong generalization ability in various vision tasks, motivating recent ReID methods to incorporate textual prompts. However, to distinguish SC and CC, prior approaches rely on fixed predefined instructions, which lack learnable context embeddings in prompts and cannot effectively handle the GEN scenario. To overcome these limitations, we propose Two-Stage Prompt Learning (TSPL), a unified framework that integrates clothes-identity decoupling and scenario-aware task prompts within VLMs. In Stage 1, appearance-decomposed prompt learning disentangles clothes and identity information under frozen encoders, producing stable embeddings where clothes cues can be selectively preserved or suppressed. In Stage 2, task-aware prompt learning trains the image encoder with learnable context embeddings guided by Stage-1 representations, enabling robust adaptation across SC, CC, and GEN conditions. Extensive experiments on five benchmarks show that TSPL achieves state-of-the-art performance under all scenarios, improving mAP by up to 9.2% on LTCC (SC) and by 6.4% on VC-Clothes (GEN), respectively. The code will be released at https://github.com/YuSuen/TSPL.
