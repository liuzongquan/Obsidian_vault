---
title: "Tone Generation in an Unsupported Language: Evaluating English-to-Limbum Translation with NLLB-200"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35646"
tags: ["NLLB-200", "Limbum声调", "低资源翻译"]
---

# Tone Generation in an Unsupported Language: Evaluating English-to-Limbum Translation with NLLB-200

微调NLLB-200研究英语到Limbum翻译中的声调生成，并发布转换语料。

[阅读原文](https://arxiv.org/abs/2611.35646)

## 内容

arXiv:2611.35646v1 Announce Type: cross
Abstract: Many African languages write tone with diacritics, so a single wrong mark can change a word's meaning while the sentence still reads fluently. We ask whether a pretrained translation model can learn to write tone in a language it never saw during pretraining, by fine-tuning NLLB-200 on about 7,000 English-Limbum sentence pairs (Limbum is a Grassfields Bantu language of Cameroon). We first find that most of the corpus is stored in a legacy font encoding that disguises vowel letters and tone marks as French accented characters; we convert and verify it. In the converted text, 41% of words carry a tone mark and 35% of running words are contested: the same word appears with different tone marks depending on context. When the model translates a word correctly, it marks tone correctly 98.5% of the time for words with a fixed tone pattern, but only 88.1% of the time for contested words. Overall translation quality is modest (chrF++ 44.3), so tone can be scored on only about half of the reference words, those the model translates correctly. Removing every tone mark changes chrF++ by just 1.9 points, so standard metrics barely register these errors. Neither encoding tone marks as separate tokens nor restoring tone after toneless translation improves on direct fine-tuning, and restoration is significantly worse for tone. A native speaker confirmed that most real tone errors change the meaning, but only about one in five automatic tone mismatches is a genuine error. The legacy encoding barely affects the model but would have invalidated every tone analysis. We release the converted corpus, code and model outputs.
