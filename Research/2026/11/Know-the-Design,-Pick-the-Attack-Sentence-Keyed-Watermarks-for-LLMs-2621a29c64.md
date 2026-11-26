---
title: "Know the Design, Pick the Attack: Sentence-Keyed Watermarks for LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34505"
tags: ["KeyedLex", "文本水印", "改写攻击"]
---

# Know the Design, Pick the Attack: Sentence-Keyed Watermarks for LLMs

研究攻击者依据公开水印设计择机擦除或伪造，提出从上一句语法派生密钥的KeyedLex水印，在改写攻击下信号损失更小。

[阅读原文](https://arxiv.org/abs/2611.34505)

## 内容

arXiv:2611.34505v1 Announce Type: new
Abstract: A watermark lets the provider of a language model recognise the text its model wrote, which matters more as generated text becomes hard to tell from human writing: provenance underpins academic integrity, the fight against misinformation and new regulation. Providers have started to watermark the text of their models, and to explain how their watermarks work. Explaining a watermark, however, also tells an attacker how to break it, and there are two ways to do so: reword the text to erase the mark, or learn the mark and copy it onto text the model never wrote. Each attack has been studied on its own. We study an attacker that reads the published design to choose between them: it erases the watermarks that are hard to learn and forges the ones that survive rewording. Against it, every existing watermark we compare fails. We propose KeyedLex, which reads its secret key from the grammar of the previous sentence, which rewording changes little, and whose detector does not need to recover the key exactly. It outperforms every watermark we compare on both models we test, losing about half of its signal where the best alternative loses two thirds, at no extra cost in text quality over the best-known watermarks.
