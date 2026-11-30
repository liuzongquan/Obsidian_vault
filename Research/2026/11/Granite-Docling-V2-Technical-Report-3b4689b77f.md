---
title: "Granite Docling V2: Technical Report"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37727"
tags: ["Granite Docling V2", "文档理解", "DocLang"]
---

# Granite Docling V2: Technical Report

发布Granite Docling V2紧凑视觉语言模型，将文档页面转为保留结构的DocLang表示。

[阅读原文](https://arxiv.org/abs/2611.37727)

## 内容

arXiv:2611.37727v1 Announce Type: new
Abstract: We present Granite Docling V2, a family of two compact vision-language models, Granite Docling V2 500M and Granite Docling V2 2B, designed around one principle: a document's representation should preserve its structure as well as its text. Each model converts a page image directly into DocLang, a structured markup language in which every element carries its type, its position on the page and its place in the reading order, from headings, paragraphs and inline math to tables with full cell structure, formulas, code, nested lists, pictures and their captions. DocLang is also designed for compact tokenization: for instance, location coordinates map to single tokens, and structures like tables take fewer tokens than in HTML. The same representation is used for annotation, training and evaluation. Our data is labeled and curated in DocLang; both models are trained in four stages: vision-language alignment through captioning, document pre-training that teaches page-to-DocLang conversion under a resolution and context curriculum, supervised fine-tuning, and reinforcement learning with verifiable rewards computed on the DocLang output. The 2B model is built from Granite 4.0 1B, pruned and distilled for faster decoding; the 500M model is built from Granite 4.0 350M and adds a learned density router that allocates additional vision tokens only to dense pages. For reinforcement learning we introduce element-level credit assignment, prefix-conditioned rollouts and a validity gate. Finally, we describe our evaluation framework, which annotates benchmarks natively in DocLang and builds on the same representation as the models, so that every system is scored on the full structure of a page rather than on flattened text. Because we revise the ground truth of public benchmarks, these scores are not comparable with those reported on the original benchmarks.
