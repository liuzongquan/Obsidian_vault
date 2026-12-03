---
title: "Confidence-Gated Extraction of Handwritten Bengali Land Records with a Fine-Tuned Vision-Language Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38024"
tags: ["孟加拉手写档案", "视觉语言模型", "置信度门控"]
---

# Confidence-Gated Extraction of Handwritten Bengali Land Records with a Fine-Tuned Vision-Language Model

微调3B视觉语言模型并以置信度门控提取孟加拉手写土地记录，单卡16GB部署，字符改动率2-4%，人工效率提升约3倍。

[阅读原文](https://arxiv.org/abs/2611.38024)

## 内容

arXiv:2611.38024v2 Announce Type: replace
Abstract: Land records in Bangladesh are handwritten registers. They contain personal data and may not leave government offices, so project operators digitise them by typing each page by hand. We describe a system, now deployed for government use, that shortens this work. A vision-language model reads each scanned page and drafts the structured record, and a person checks the draft instead of typing it. The model has 3 billion parameters, is fine-tuned on about 130,000 labelled pages, and runs locally on a single 16 GB graphics card. We evaluate two tasks: reading register index pages and extracting full records. On villages not seen in training, the model's field score (the mean of per-field scores) is 95% and 97%, and a reviewer would have to change 2-4% of the characters. The strongest commercial model we tested, Claude Opus 5.5 given worked examples, reaches 79% and 81% on the same pages and leaves 10-12% of the characters to change. The model's token probabilities also show which fields are likely to be wrong. With a fixed threshold on them, 53% of index pages go to a quick check, and 99.3% of those pages are fully correct. Two changes we tried did not raise the score: training on explanations written by a commercial model, and, in the settings we could run, a model with 7 billion parameters. In a timing study, operators worked 3.0 (index) and 2.9 (full records) times faster with the system than by typing, without loss of accuracy.
