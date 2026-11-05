---
title: "Familiar letters, not related languages, let unseen languages into a shared space of meaning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06006"
tags: ["GlyphMind", "无分词器", "跨语言对齐"]
---

# Familiar letters, not related languages, let unseen languages into a shared space of meaning

无分词器视觉Transformer在27种文字上预训练，发现熟悉字形而非同语系让未见语言进入共享语义空间。

[阅读原文](https://arxiv.org/abs/2611.06006)

## 内容

arXiv:2611.06006v1 Announce Type: new
Abstract: Hundreds of languages have written text but almost no translations, and whether a model learning one from untranslated text builds on a related language or familiar letters is unclear: they usually coincide. Here we show that familiar letters, not a related language, let an unseen language into a shared space of meaning. GlyphMind, a tokenizer-free vision transformer that reads text as pixels and lets any sentence be shown in any script, was pretrained to align translations across 27 writing systems. Adapted on untranslated Lao, a language and script it had never seen, it retrieved English translations seven times as often as the strongest simple baseline. Rewritten in unfamiliar letters, Lao did not enter although its close relative Thai was in pretraining; Santali, which had none, entered in Devanagari, familiar from Hindi, but not in its own script. Transliteration into familiar scripts may thus open multilingual models to languages without translations.
