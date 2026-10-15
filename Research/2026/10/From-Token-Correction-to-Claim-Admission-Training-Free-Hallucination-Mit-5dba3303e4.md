---
title: "From Token Correction to Claim Admission: Training-Free Hallucination Mitigation for Large Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17706"
tags: ["EGVCA", "视觉语言模型", "幻觉缓解"]
---

# From Token Correction to Claim Admission: Training-Free Hallucination Mitigation for Large Vision-Language Models

提出免训练框架EGVCA，以图像依赖支持度准入语义主张，在POPE九种设置中八种取得最高F1。

[阅读原文](https://arxiv.org/abs/2610.17706)

## 内容

arXiv:2610.17706v1 Announce Type: cross
Abstract: Large vision-language models often exhibit object hallucination, generating claims that are not supported by the input image. To mitigate this issue, we propose Evidence-Guided Visual Claim Admission (EGVCA), a training-free framework that admits a semantic claim only when it receives sufficient image-dependent support. EGVCA measures this support by comparing the claim likelihood under the observed image and a visual-null input. For captioning, it controls semantic expansion without altering token generation. For binary visual question answering, it combines atomic visual support with the image-induced change in the model's native Yes--No margin. Experiments on CHAIR, POPE, and MME across three LVLM backbones show that EGVCA substantially reduces object hallucination while preserving caption quality. It achieves the highest POPE F1 in eight of nine backbone--sampling settings and improves the native MME total score on all three backbones. These results demonstrate the effectiveness of claim-level admission as a simple alternative to token-level distribution correction.
