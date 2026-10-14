---
title: "Scaling Creative Writing Beyond Story-Centric Data with Attribute-Guided Genre Expansion"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.13947"
tags: ["体裁扩展", "Multi-Genre", "创意写作"]
---

# Scaling Creative Writing Beyond Story-Centric Data with Attribute-Guided Genre Expansion

提出属性引导体裁扩展框架，构建含13类体裁5万样本语料提升模型创作能力。

[阅读原文](https://arxiv.org/abs/2608.13947)

## 内容

arXiv:2608.13947v2 Announce Type: replace
Abstract: High-quality creative writing data for large language models (LLMs) remains dominated by story-centric data, limiting models' ability to follow the structural and functional conventions of diverse creative formats. We propose an attribute-guided genre expansion framework for scaling creative writing data beyond story generation. By separating thematic breadth from genre-form control, our framework leverages human-authored story prompts as diverse creative seeds, while utilizing manually curated genre attributes to enforce distinct structural, stylistic, and formatting conventions. We combine these to prompt strong LLMs for genre-faithful query-response pairs, which are then quality-filtered. Applying this framework, we construct the Multi-Genre Collection, a 50K-example corpus spanning 13 creative genres, including story, rap, lyrics, scripts, game design, character design, and other creative formats. Experiments across out-of-distribution writing benchmarks and held-out genre diagnostics demonstrate that models fine-tuned on our data consistently surpass not only base models and writing-specialized baselines, but also models trained on existing writing corpora. Genre-count ablations further indicate that controlled genre expansion, rather than story-centric scaling alone, is a key driver of robust creative writing capability.
