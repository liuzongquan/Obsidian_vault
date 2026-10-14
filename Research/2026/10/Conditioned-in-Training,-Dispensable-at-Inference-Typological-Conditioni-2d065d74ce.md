---
title: "Conditioned in Training, Dispensable at Inference: Typological Conditioning for Multilingual Speech Translation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.16026"
tags: ["TypoCast", "类型学条件", "语音翻译"]
---

# Conditioned in Training, Dispensable at Inference: Typological Conditioning for Multilingual Speech Translation

提出TypoCast前端以源语言类型学轮廓为条件，通过层次语言编码和双路专家适配器提升多语言语音翻译，在CVSS-C上超越S2ST-Omni且仅228M可训练参数。

[阅读原文](https://arxiv.org/abs/2605.16026)

## 内容

arXiv:2605.16026v2 Announce Type: replace-cross
Abstract: Multilingual speech translation frontends built on speech large language models typically condition on language identity, as a learned embedding or a prompted language name. Such a signal, however, is learned separately for each language and transfers nothing between typologically related languages. In this paper, we present TypoCast, a frontend that conditions on the typological profile of the source language rather than on its label alone. A typology-informed hierarchical language encoding represents each language by its morphological type, constituent order and family, so that supervision is shared among related languages. A dual-route mixture-of-experts adapter routes inputs through a shared typological route together with a per-language residual, and a typology-aware prompt conveys the same profile to the decoder. Extensive experiments on CVSS-C demonstrate that TypoCast surpasses state-of-the-art speech-to-speech translation systems on French, German and Spanish to English, averaged over the three directions, and outperforms the identity-conditioned S2ST-Omni on every language of a seven-language inventory, with only 228M trainable parameters. Ablation studies further reveal that the conditioning signal acts during training and is dispensable at inference: a model trained without it is consistently worse, whereas removing it from a trained model changes BLEU by less than 0.2, and expert usage is consistent with the signal shaping how adapter capacity is divided among languages.
