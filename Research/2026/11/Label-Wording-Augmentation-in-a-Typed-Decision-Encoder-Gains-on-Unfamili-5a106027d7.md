---
title: "Label-Wording Augmentation in a Typed-Decision Encoder: Gains on Unfamiliar Words, Not on Abbreviations or Codes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08439"
tags: ["标签措辞", "跨编码器", "俄语"]
---

# Label-Wording Augmentation in a Typed-Decision Encoder: Gains on Unfamiliar Words, Not on Abbreviations or Codes

比较Ru-Jev两版本，发现标签措辞增强在生词上提升准确率，但对缩写和不透明代码无增益。

[阅读原文](https://arxiv.org/abs/2611.08439)

## 内容

arXiv:2611.08439v2 Announce Type: replace-cross
Abstract: Typed-decision models score options that the caller supplies at request time, so their accuracy depends on label wording that the model's developer does not control. We compare two releases of a 307M-parameter multilingual cross-encoder, Ru-Jev, trained on thirteen Russian-language tasks; the later release adds an augmentation that presents labels in several surface forms. Holding questions fixed and varying only how eighteen routing labels are worded, we evaluate ten label vocabularies, produced by three separate processes and checked for overlap with the training data, with five candidates per question and, for eight of them, also with eighteen. On held-out vocabularies made of ordinary or borrowed words (English-derived jargon, office slang, department names), the augmented release has higher point accuracy in all fourteen cells, by up to 0.24; eleven differences survive a Holm correction and eight have a label-level interval that excludes zero. Two runs trained by mistake without the transliterated label forms stay at the earlier release's level on jargon. The comparison is between two trained releases, not a controlled ablation. On abbreviations and opaque codes the augmented release gives no usable gain: on the 17 abbreviations unrelated to training it is lower (-0.060, Holm p=0.017), and on opaque codes it stays near chance once labels related to training options are removed. With eighteen candidates confident errors rise on jargon and slang. On two datasets neither release saw, accuracy moves by -8.4 and +5.6 points; one additive bias per option, fitted on half of the rows, narrows these to -3.4 and +1.4 points. We also report four evaluation hazards from comparing the two releases.
