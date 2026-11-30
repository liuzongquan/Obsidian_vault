---
title: "Crossfeed: Self-Improving Unified Audio Models across Understanding, Judging, and Generation with Zero External Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36734"
tags: ["Crossfeed", "音频统一模型", "自生成数据"]
---

# Crossfeed: Self-Improving Unified Audio Models across Understanding, Judging, and Generation with Zero External Data

提出Crossfeed后训练框架，统一音频模型用自生成数据同时改进理解、评判与生成。

[阅读原文](https://arxiv.org/abs/2611.36734)

## 内容

arXiv:2611.36734v1 Announce Type: cross
Abstract: Recent post-training methods have explored ways to improve the audio understanding of large audio language models, but they typically rely on real audio corpora or external models such as audio synthesizers, teachers, and judges. The ability of unified audio models to generate both text and audio raises a natural question: can these models generate their own training data and use it to improve themselves? We introduce Crossfeed, a post-training framework that improves the understanding, judging, and generation capabilities of a unified audio model with zero external data and no teacher models. In this framework, the model synthesizes non-speech sound and speech from self-generated captions, transcripts, and dialogue scripts. By constructing labeled data and preference pairs from its own outputs, the model trains itself to improve all three capabilities. We also find that self-merging, which retains half of each fine-tuning update, leads to more consistent improvements across model capabilities. Experiments on UNISON and Audex-2B show that Crossfeed improves performance on most benchmarks spanning understanding, judging, and generation.
