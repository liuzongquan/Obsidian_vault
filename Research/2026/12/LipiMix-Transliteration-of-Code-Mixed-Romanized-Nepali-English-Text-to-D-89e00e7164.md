---
title: "LipiMix: Transliteration of Code-Mixed Romanized Nepali-English Text to Devanagari Script"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41692"
tags: ["LipiMix", "尼泊尔语", "音译"]
---

# LipiMix: Transliteration of Code-Mixed Romanized Nepali-English Text to Devanagari Script

构建44.4万句罗马化尼泊尔语-英语语料，微调ByT5转写至天城文，CER 5.96%、WER 21.85%。

[阅读原文](https://arxiv.org/abs/2611.41692)

## 内容

arXiv:2611.41692v1 Announce Type: new
Abstract: Informal Nepali digital communication heavily relies on code-mixed text, interleaving Romanized Nepali with English within the same utterance. These highly inconsistent and non-standardized writing styles remain challenging for NLP systems trained on formal Devanagari corpora. We present LipiMix, a low-resource system for transliterating code-mixed Romanized Nepali-English text into Devanagari script. Our contributions are threefold. First, we build a large-scale corpus by collecting 2.77M+ YouTube and Facebook comments, retaining 444K+ usable Romanized sentences after cleaning, and constructing a Phonetic Variant Dictionary (PVD) that maps 92.7K+ spelling variants to 15.6K+ canonical forms. Second, we create a manually annotated parallel corpus of 20.5K sentence pairs, expanded to 85.8K+ via PVD-based augmentation. Third, we fine-tune ByT5 and mT5 seq2seq models on this corpus. Our best model, ByT5 fine-tuned on augmented data, achieves CER of 5.96% and WER of 21.85%, outperforming several publicly available Nepali transliteration systems. Homophonic ambiguity and diacritic errors remain key limitations. All the datasets, model checkpoints, and code are publicly released at https://github.com/oceangiri23/Transliteration
