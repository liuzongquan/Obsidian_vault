---
title: "What the model knows but does not say: monitoring medical LLMs through verbalized thoughts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24994"
tags: ["思维通道", "医疗LLM", "激活文本化"]
---

# What the model knows but does not say: monitoring medical LLMs through verbalized thoughts

用自然语言自编码器将医疗多模态LLM激活转为文本，发现思维通道比输出更能检测临床攻击注入。

[阅读原文](https://arxiv.org/abs/2611.24994)

## 内容

arXiv:2611.24994v1 Announce Type: cross
Abstract: Efforts to keep clinical language models safe have concentrated on what enters and leaves the model, but a manipulated model can return an answer that looks entirely ordinary. Here we show that the model's own internal state, rendered in plain language, exposes manipulations the output conceals. Using a natural-language autoencoder, we translate the activations of a multimodal LLM (Gemma-3-27B) into text and let an input-blind judge read this verbalized internal state (the thoughts channel) and the model's answer separately. Across two clinical attack objectives (omitting a pathology, covertly recommending a drug), two input modalities, and two delivery mechanisms, the thoughts channel caught the injection significantly more often than the answer in all eight injected conditions (p<0.05), while both channels held near-zero false-positive rates on clean inputs; the omission result carried over to Llama-3.3-70B. The thoughts channel also registered unsafe clinical requests as harmful while the model was still reading them, before it decided whether to refuse. None of this requires retraining: an off-the-shelf verbalizer and a general-purpose judge are enough.
