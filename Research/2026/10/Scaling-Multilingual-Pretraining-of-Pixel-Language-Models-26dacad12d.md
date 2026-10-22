---
title: "Scaling Multilingual Pretraining of Pixel Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29681"
tags: ["MPIXEL", "像素语言模型", "多语言预训练"]
---

# Scaling Multilingual Pretraining of Pixel Language Models

沿更多语言、更多文字与更大容量三条轴训练MPIXEL像素语言模型，在83种语言的五项任务上分析扩展规律。

[阅读原文](https://arxiv.org/abs/2610.29681)

## 内容

arXiv:2610.29681v1 Announce Type: cross
Abstract: Pixel language models process text as rendered images instead of a finite vocabulary, which gives them strong cross-lingual transfer abilities. However, not much is known about how these abilities are influenced by larger-scale pretraining. In this paper, we train a family of MPIXEL models along three axes of variation: more languages, more scripts, and larger model capacity under fixed per-language compute. In evaluations on five tasks covering 83 languages, we find that scaling acts locally: each axis improves the added languages and scripts, while increased capacity mitigates the curse of multilinguality from pretraining on more languages. Transfer to unseen scripts improves with multilingual pretraining, but does not further improve with scaling. On typologically distant low-resource languages, our models outperform subword and character-level baselines across many writing systems. We also show that larger pixel models reserve more layers for visual processing, and that cross-lingual alignment weakens as more languages are added. Overall, our findings characterize how multilingual scaling improves pixel language models.
