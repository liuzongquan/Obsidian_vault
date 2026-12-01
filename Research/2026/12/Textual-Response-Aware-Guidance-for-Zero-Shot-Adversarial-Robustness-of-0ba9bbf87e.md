---
title: "Textual Response-Aware Guidance for Zero-Shot Adversarial Robustness of Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40309"
tags: ["TRAG", "对抗鲁棒性", "视觉语言模型"]
---

# Textual Response-Aware Guidance for Zero-Shot Adversarial Robustness of Vision-Language Models

提出文本响应感知引导TRAG，用文本编码器对局部扰动的响应约束视觉表征漂移，提升VLM零样本对抗鲁棒性。

[阅读原文](https://arxiv.org/abs/2610.40309)

## 内容

arXiv:2610.40309v3 Announce Type: replace-cross
Abstract: Vision-language models (VLMs) exhibit strong zero-shot generalization but remain vulnerable to adversarial attacks. Existing adversarial fine-tuning methods often use pre-trained model guidance to preserve image--text alignment while improving robustness. Our analysis of visual representation drift reveals complementary limitations of two representative forms of guidance. Matching visual features constrains all directions equally, providing broad coverage without semantic emphasis. Matching prediction distributions prioritizes semantically relevant directions, but remains limited by the candidate texts and prediction probabilities. These limitations can hinder preservation of pre-trained image--text relationships and degrade zero-shot performance. We therefore propose Textual Response-Aware Guidance (TRAG), which constrains visual representation drift using the pre-trained text encoder's responses to local variations in input embeddings. TRAG constructs anchor-level constraints from the response directions and magnitudes around semantic anchors, then aggregates them using pre-trained image--anchor relevance, yielding an image-adaptive constraint. Extensive experiments across architectures and tasks demonstrate state-of-the-art clean and robust performance. Further analysis shows that TRAG helps preserve pre-trained image--text relationships.
