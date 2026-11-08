---
title: "Ru-Jev v1.3: label augmentation helps with unfamiliar words, not abbreviations or codes (10 vocabularies, 2 candidate-set sizes, per-row files included)"
source: "Hugging Face Forums"
category: "英文社区"
score: 75
published: "2026-11-08T02:10:03+08:00"
link: "https://discuss.huggingface.co/t/ru-jev-v1-3-label-augmentation-helps-with-unfamiliar-words-not-abbreviations-or-codes-10-vocabularies-2-candidate-set-sizes-per-row-files-included/191552"
tags: ["Ru-Jev", "标签增强", "mmBERT"]
---

# Ru-Jev v1.3: label augmentation helps with unfamiliar words, not abbreviations or codes (10 vocabularies, 2 candidate-set sizes, per-row files included)

Ru-Jev v1.3研究显示训练时用多种标签表述可提升对生僻词的处理，但对缩写与代码无效。

[阅读原文](https://discuss.huggingface.co/t/ru-jev-v1-3-label-augmentation-helps-with-unfamiliar-words-not-abbreviations-or-codes-10-vocabularies-2-candidate-set-sizes-per-row-files-included/191552)

## 内容

Ru-Jev is an open typed-decision model: you pass a context and a set of candidate options, it returns a probability for each option. It is a pointwise cross-encoder on mmBERT-base (307M parameters, 110M outside the embeddings), MIT for weights and code, and it runs on CPU. It is trained and evaluated on Russian-language data.

Preprint: [[2611.08439] Label-Wording Augmentation in a Typed-Decision Encoder: Gains on Unfamiliar Words, Not on Abbreviations or Codes](https://arxiv.org/abs/2611.08439)  
Model: [besktech/ru-jev · Hugging Face](https://huggingface.co/besktech/ru-jev)  
Code, per-row predictions and scripts: `github.com/beskvladimir-create/ru-jev`

v1.3 presents each label in several surface forms during training. To see what that buys, I held 1,000 scenario-routing questions fixed and renamed the 18 labels with 10 vocabularies, each scored with 5 candidates per question (chance 0.20), and eight of them also with all 18 (chance 0.056). Since each option is scored independently, the 5-candidate result is computed exactly from the 18-candidate run. Every label was checked against all training option strings by exact match and prefix in both directions. Tests are exact McNemar with a Holm correction over 23 comparisons, plus a bootstrap that resamples labels.

The overlap check mattered. The English-key and Russian-word vocabularies are training styles for both releases, so they are controls. The Russian phrase is a training style for v1.3 only. The held-out vocabularies are below.

| Vocabulary, slice | 5 candidates: v1.1 → v1.3 | 18 candidates: v1.1 → v1.3 |
| --- | --- | --- |
| English-derived jargon, strict (11 labels, no exact or prefix match to training) | 0.550 → 0.786 | 0.328 → 0.470 |
| Department names (no exact match; 2 of 18 share a prefix with a training option) | 0.835 → 0.869 | 0.632 → 0.733 |
| Descriptive sentences (no exact match; all share a prefix with a training option) | 0.939 → 0.958 | 0.848 → 0.878 |
| Office slang, strict | 0.595 → 0.761 | 0.369 → 0.419 (n.s. after Holm) |
| Abbreviations, clean | 0.420 → 0.360 | not scored |
| Opaque codes, strict | 0.135 → 0.168 (n.s.) | 0.018 → 0.061, both at or below chance |

On every held-out vocabulary made of words, v1.3 is more accurate in both settings. On abbreviations and opaque codes there is no usable gain. The slang and opaque-code vocabularies were written in a separate session with no access to the model or to any scores, and the reading rule for the 18-candidate slang comparison was recorded before the score files were opened. By that rule the slang gain counts as transfer (raw p = 0.016), but it does not survive the correction, and per label it is a reshuffle.

Confidence is mixed. Where accuracy rises, the risk–coverage area mostly falls. With 18 candidates, though, wrong answers above 0.8 confidence rise on jargon (all labels, 79 to 109 per 1,000) and on slang, because v1.3 is more confident overall; on department names they fall.

On two datasets neither release trained on, news headline topics and CEDR emotions, v1.3 is 8.4 points below v1.1 and 5.6 above it. Laya, an open model on the same backbone, beats both releases on emotions and sits between them on headlines. On the six RussianSuperGLUE tasks with identical options, both releases answer exactly 8,120 of 10,157 correctly.

Getting here took four fixes to my own evaluation code: a validation split coupled to a shared random stream, row matching on input text alone, two denominators in one table, and an integrity check against a stale data copy. The two releases differ in more than the augmentation (a fixed split and one more epoch), so this compares two trained models rather than a clean ablation. Two replicates of the v1.1 recipe scored 0.658 and 0.622 on jargon with 5 candidates, against 0.633 for the release, so small differences should not be read as reproducible; the jargon gain is large relative to that spread.

Two questions for the forum. Is there a sound protocol for perturbing ordinal-scale labels without disturbing their order semantics? And has anyone found an augmentation that helps with abbreviation-style labels?

The name references Jev, a commercial decision model by TypeSafe AI. Ru-Jev is independent, not affiliated with TypeSafe AI and not trained on Jev outputs.

5 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/ru-jev-v1-3-label-augmentation-helps-with-unfamiliar-words-not-abbreviations-or-codes-10-vocabularies-2-candidate-set-sizes-per-row-files-included/191552)
