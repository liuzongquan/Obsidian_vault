---
title: "BTS: Blind Trust Syndrome in Vision-Language Models (VLMs) via Pointwise Mutual Information and Image-Free Contrastive Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38980"
tags: ["盲信综合征", "VLM", "对比解码"]
---

# BTS: Blind Trust Syndrome in Vision-Language Models (VLMs) via Pointwise Mutual Information and Image-Free Contrastive Decoding

提出盲信综合征度量与图像去除对比解码等价于PMI重排，门控解码在POPE上不改变答案却减少70-76%改动。

[阅读原文](https://arxiv.org/abs/2611.38980)

## 内容

arXiv:2611.38980v1 Announce Type: cross
Abstract: Vision-language models (VLMs) can answer as if they had not looked at the image. We study this failure, which we call Blind Trust Syndrome, by comparing each next-token distribution with the one the same model produces when the image is removed. The resulting token-level BTS score detects wrong answers on POPE with AUROC 0.71-0.77 on LLaVA-1.5-7B, but a simpler pointwise mutual information (PMI) signal detects them significantly better (0.78-0.81). We show that contrastive decoding against the image-removed stream is exactly a PMI re-ranking, derive the condition under which it changes the output, and prove that a zero-threshold PMI gate preserves every answer flip when the image-free distribution is concentrated on the two answers. Across 7,200 POPE test questions the gated decoder changes no yes/no answer relative to always-on correction, yet edits 70-76% fewer responses. On LLaVA-1.5-7B, image-removed contrast raises adversarial POPE accuracy from 83.58% to 84.50% (exact McNemar p=0.004), whereas a noised-image contrast under the same greedy baseline lowers it to 80.71%. Across LLaVA-1.5-7B, LLaVA-1.5-13B and LLaVA-NeXT, image-removed contrast is at least as accurate as greedy decoding on all nine model-split pairs and significantly better on four after Bonferroni correction. The benefit does not transfer to long captions: neither form of contrast reduces CHAIR hallucination, and image-removed contrast significantly increases CHAIR\_I. Preference optimization against the model's own blind answers (PAPO) lowers POPE accuracy on two of three splits and does not significantly change CHAIR. The size of a reported gain can depend on the decoding baseline.
