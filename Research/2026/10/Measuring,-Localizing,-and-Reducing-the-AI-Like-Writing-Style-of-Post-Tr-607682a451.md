---
title: "Measuring, Localizing, and Reducing the AI-Like Writing Style of Post-Trained LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.30526"
tags: ["PASTA", "写作风格", "激活消融"]
---

# Measuring, Localizing, and Reducing the AI-Like Writing Style of Post-Trained LLMs

论文分析后训练使 LLM 写作风格更 AI 化，提出免训练 PASTA 消融对齐方向以降低检测率。

[阅读原文](https://arxiv.org/abs/2605.30526)

## 内容

arXiv:2605.30526v3 Announce Type: replace-cross
Abstract: Post-trained language models often exhibit a recognizable AI-like writing style, yet its connection to post-training and internal representations remains poorly understood. In this work, we study whether post-training introduces or amplifies AI-like stylistic regularities and whether these regularities have a localized internal signature. To this end, we compare human text, base-model generations, and aligned-model generations under matched human-source prefixes. Aligned generations show lower human-corpus affinity and higher AI-detection rates than base generations, suggesting that post-training shifts generated text away from human-corpus style and toward detector-visible AI-like text. We then introduce PASTA (Post-training Alignment Signature Targeted Ablation), a training-free method that estimates a post-training alignment signature from aligned-base residual contrasts and ablates the corresponding direction during decoding. Across 11 aligned models and 6 AI-detectors, PASTA lowers the detection rate for most aligned models; this effect transfers well across detectors and is not reproduced by random directions. Qualitative analysis suggests that PASTA generations remain relevant and coherent while exhibiting greater stylistic variation. Together, these results show that AI-like stylistic effects of post-training can be measured, localized, and causally tested through activation ablation.
