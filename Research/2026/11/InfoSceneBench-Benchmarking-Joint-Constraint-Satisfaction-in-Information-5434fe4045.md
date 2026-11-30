---
title: "InfoSceneBench: Benchmarking Joint Constraint Satisfaction in Information-Rich Image Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36216"
tags: ["InfoSceneBench", "图文生成", "约束满足"]
---

# InfoSceneBench: Benchmarking Joint Constraint Satisfaction in Information-Rich Image Generation

提出InfoSceneBench，评估信息密集图像生成中文本、属性、布局与语义约束的联合满足。

[阅读原文](https://arxiv.org/abs/2611.36216)

## 内容

arXiv:2611.36216v1 Announce Type: cross
Abstract: Generating information-rich images---such as posters, flowcharts, and technical diagrams---requires text-to-image models to render specified text accurately, bind visual attributes to the intended elements, follow prescribed layouts, and ensure that labels, values, and other scene elements preserve their intended associations and logical relationships. Existing benchmarks typically assess text rendering separately from attribute binding and layout, while more comprehensive assessments have largely focused on specific domains, such as commercial design. However, whether models can jointly satisfy these requirements across diverse information-rich scenes remains insufficiently evaluated. To address this gap, we introduce \textbf{InfoSceneBench}, a benchmark comprising 1,260 prompts across six scene families, 31 subcategories, and three difficulty levels, with each prompt combining requirements for text, visual attributes, layout, and information relationships. We further equip InfoSceneBench with \textbf{InfoScene-Eval}, a four-dimensional evaluation framework assessing text rendering, attribute binding, layout control, and semantic-functional consistency through OCR-based text matching, targeted visual verification, and independent holistic assessment. Experiments with 16 generation configurations reveal distinct capability profiles across the four dimensions and lower performance at higher difficulty levels. On 385 human-annotated images, InfoScene-Eval achieves a Spearman correlation of 0.856 with human judgments. The benchmark dataset and evaluation code are provided in the supplementary material.
