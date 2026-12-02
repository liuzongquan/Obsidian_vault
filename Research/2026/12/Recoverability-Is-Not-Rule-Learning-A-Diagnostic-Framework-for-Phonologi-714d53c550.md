---
title: "Recoverability Is Not Rule Learning: A Diagnostic Framework for Phonological Probing of Speech SSL Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01164"
tags: ["语音SSL", "音系探测", "ATR和谐"]
---

# Recoverability Is Not Rule Learning: A Diagnostic Framework for Phonological Probing of Speech SSL Models

用阿萨姆语ATR元音和谐检验四个语音自监督模型，发现音素可恢复但不等于学到生成性音系过程。

[阅读原文](https://arxiv.org/abs/2612.01164)

## 内容

arXiv:2612.01164v1 Announce Type: cross
Abstract: High probe performance is often taken as evidence that speech representations encode linguistic structure, but recoverability alone cannot establish that a productive phonological process has been learned. We examine this distinction using Assamese advanced tongue root (ATR) vowel harmony and four frozen self-supervised speech models (S3Ms) (XLS-R-300m, MMS-300m, wav2vec2-large, and HuBERT-large). We propose a diagnostic framework that separates acoustic recoverability, reconstruction from surface vowel composition, and process-level encoding. In human speech, the ATR category of individual vowels is recoverable from all models (83.6-86.3% accuracy), compared with 79.7% for an MFCC baseline. Word-level harmony type is also recoverable with nearly identical mean accuracy in multilingual and English-only models. However, harmony status can be reconstructed from constituent vowel predictions at comparable accuracy. Masking the target vowel before encoding shows that some ATR information is recoverable from the surrounding vowels, but a target-free symbolic classifier does at least as well, and the representations show no reliable directional asymmetry. In synthetic speech, ATR is highly recoverable within each TTS system, whereas human-to-TTS transfer is weaker for both S3M and MFCC representations. Replacing an intervening vowel with the blocker /A/ lowers [+ATR] probability in Assamese and Bengali but not consistently in English. The results show strong recoverability without clear evidence of a productive harmony process and motivate a stricter interpretation of phonological probing results.
