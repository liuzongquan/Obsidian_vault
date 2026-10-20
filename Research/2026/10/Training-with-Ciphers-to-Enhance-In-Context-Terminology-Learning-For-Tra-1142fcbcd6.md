---
title: "Training with Ciphers to Enhance In-Context Terminology Learning For Translation from Rare Languages"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24593"
tags: ["RareCipherFT", "术语学习", "低资源翻译"]
---

# Training with Ciphers to Enhance In-Context Terminology Learning For Translation from Rare Languages

提出RareCipherFT用字符打乱密文训练上下文术语学习，七组翻译方向中术语召回提升5-15个百分点且COMET不降。

[阅读原文](https://arxiv.org/abs/2610.24593)

## 内容

arXiv:2610.24593v1 Announce Type: new
Abstract: Fine-tuning LLMs with in-context examples (IC-Train) lets translation models adapt to new parallel data at deployment, but it is unclear whether they actually learn the translations of rare terms from those examples. We formalize this capability as in-context term learning (ICTL). We show that standard IC-Train develops this capability only weakly, and propose RareCipherFT, which strengthens it without any lexical resources. RareCipherFT pairs each training target with in-context examples that share a rare term with it. It then replaces that term with a character-shuffled cipher in both the context and the reference, so the term can only be recovered by copying from context. The ciphered fraction of training data is annealed to preserve translation quality. Across seven translation directions between English and Tamil, Assamese, Mizo, Nepali and Hausa, and four models from 1B to 7B parameters, RareCipherFT raises term recall over standard IC-Train by 5-15 absolute points without lowering COMET. Probes using synonyms, nonce words and controls for shared surface context show that these gains come from linking source terms to their in-context translations rather than from shortcuts.
