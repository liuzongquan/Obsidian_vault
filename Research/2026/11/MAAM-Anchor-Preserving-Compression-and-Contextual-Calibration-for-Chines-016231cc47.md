---
title: "MAAM: Anchor-Preserving Compression and Contextual Calibration for Chinese Discriminatory Language Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.09114"
tags: ["MAAM", "中文歧视语言", "ChLGBT"]
---

# MAAM: Anchor-Preserving Compression and Contextual Calibration for Chinese Discriminatory Language Detection

提出MAAM通过保留歧视相关语义锚点并结合语境先验校准，发布8120条中文LGBT相关歧视语言数据集ChLGBT。

[阅读原文](https://arxiv.org/abs/2606.09114)

## 内容

arXiv:2606.09114v2 Announce Type: replace
Abstract: Chinese discriminatory-language detection is challenging because harmful intent is often implicit and context-dependent. We propose MAAM (Myopia--Astigmatism Anchor Mechanism), a lightweight, model-agnostic framework inspired by functional visual blur: rather than preserving every token equally, MAAM retains discrimination-relevant semantic anchors and calibrates them with C--I--S contextual priors (Contextual Tone, Group Identity, and Stance Polarity). We also introduce ChLGBT, to our knowledge the first Chinese LGBT-focused discriminatory-language dataset, with 8,120 manually annotated samples and three ordinal labels: explicit bias, implicit bias, and emotional intensity. Across strong encoder baselines, MAAM improves all three prediction dimensions, with consistent gains in accuracy, F1, Brier score, and expected calibration error. Compared with frontier LLM baselines under zero-shot and few-shot prompting protocols, MAAM remains competitive while offering stronger compactness and stability. These results suggest that interpretable anchor preservation and contextual calibration provide a practical alternative to heavier model scaling for Chinese discriminatory-language assessment.
