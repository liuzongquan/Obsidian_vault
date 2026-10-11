---
title: "Pretrained self-supervised speech models can recognize unseen consonants"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 76
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.11542"
tags: ["自监督语音", "搭嘴音", "Khoisan语"]
---

# Pretrained self-supervised speech models can recognize unseen consonants

在两种Khoisan语上微调Wav2Vec2与HuBERT，发现自监督语音模型对未见搭嘴音的识别准确率高于非搭嘴音。

[阅读原文](https://arxiv.org/abs/2606.11542)

## 内容

arXiv:2606.11542v2 Announce Type: replace-cross
Abstract: Modern pretrained self-supervised automatic speech recognition models are trained on large-scale audio data to encode speech into contextualized representations. However, their training data are heavily skewed toward high-resource languages with little data from low-resource languages, raising concerns about the potential underrepresentation of typologically uncommon speech sounds such as click consonants primarily found in Khoisan languages. This leads to our central research question: Can these models recognize click consonants as accurately as other speech sounds? To address this question, we fine-tune and compare pretrained self-supervised speech models (Wav2Vec2 and HuBERT) on data from two click-rich Khoisan languages (G|ui and West !Xoon). Our results reveal that the fine-tuned models consistently recognize clicks more accurately than non-clicks, suggesting that self-supervision enables generalization across human speech sounds including rare phonemes.
