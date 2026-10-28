---
title: "Look Only When Needed: Certificate-Guided Visual Routing for Efficient Diffusion VLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36671"
tags: ["LOWN", "扩散VLM", "视觉路由"]
---

# Look Only When Needed: Certificate-Guided Visual Routing for Efficient Diffusion VLMs

提出LOWN在扩散VLM解码时按需处理图像，仅在无图预测与图像条件预测不一致时读图；十基准保留99.6%分数且FLOPs降至35.3%。

[阅读原文](https://arxiv.org/abs/2610.36671)

## 内容

arXiv:2610.36671v1 Announce Type: cross
Abstract: Diffusion vision-language models (DVLMs) process their entire input at every denoising step. Since visual tokens make up 89-97% of this input on the benchmarks we study, most of the decoding computation is spent repeatedly processing the same image. Visual token pruning methods partially relieve this burden by removing part of the visual tokens, but they lose the removed information and still process the remaining image at every step. To measure how often the image is actually needed, we compare LLaDA-V's predictions with and without the image at every decoding step and find that removing the image changes a token being unmasked at only 22.8% of steps on average and at as few as 7.9%. We therefore propose LOWN, a decoding method that decides at every step whether to process the image and how many tokens to unmask. LOWN predicts the masked tokens without the image and processes the image only when this prediction disagrees with the last image-conditioned prediction. Agreement certifies the earlier prediction for reuse, and the number of certified tokens sets how many are unmasked in that step. We further observe that the need for the image differs across benchmarks, so LOWN's adaptive decision is needed rather than a fixed schedule. Without training or a tuned threshold, LOWN retains 99.6% of LLaDA-V's score on ten benchmarks at 35.3% of the decoding FLOPs on average. LOWN also generalizes across LLaDA-based DVLMs, composes orthogonally with visual token pruning, and runs under key-value caching for further efficiency gains. Code and project page are available at https://hyeon9698.github.io/LOWN/
