---
title: "Where the Image Sits: Vision-Text Order Bias in Jev"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28535"
tags: ["VLM", "图文顺序偏差", "Jev读出"]
---

# Where the Image Sits: Vision-Text Order Bias in Jev

测量Jev式单次读出图文顺序偏差，后缀放置翻转41%决策并降准确率18.6点。

[阅读原文](https://arxiv.org/abs/2611.28535)

## 内容

arXiv:2611.28535v1 Announce Type: new
Abstract: Jev-style system-1 decision models read a choice from a single prefill. They restrict the next-token distribution to the supplied option labels and return a distribution over the options, with no generation and no parsing. Recent work shows that generative vision-language models are sensitive to the relative order of image and text tokens. We ask whether that sensitivity reaches this Jev-style readout. The answer is always read at the end of the prompt, so moving the image changes the distance from the visual evidence to the decision, but never the position at which the decision is read. Using four placements---prefix, pre-question, pre-options, and suffix---and holding the option listing fixed, we measure argmax flips, total variation, accuracy, calibration, and label marginals. Suffix placement flips 41.0% of decisions and lowers accuracy by 18.6 points. Averaged over the four slots, the curve is monotone, not U-shaped. That shape differs from prior results on generative vision-language models. The effect survives a battery of controls. We also introduce prefix--question averaging (P+Q), a two-forward readout that averages the prefix and pre-question distributions. It is at least as accurate as prefix and outperforms the prior baselines. Our code and data are publicly available at https://github.com/Youzhi333/Visual\_Tex\_Order\_Bias\_Jev.
