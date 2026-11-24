---
title: "Let Androids Dream: From Visual Elements to Emergent Implications via Contextual Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.17019"
tags: ["LAD", "图像隐喻", "上下文对齐"]
---

# Let Androids Dream: From Visual Elements to Emergent Implications via Contextual Alignment

提出免训练框架LAD，通过视觉结构解析与上下文检索对齐，将GPT-4o-mini隐喻题准确率从44%提至74%。

[阅读原文](https://arxiv.org/abs/2505.17019)

## 内容

arXiv:2505.17019v3 Announce Type: replace-cross
Abstract: Image metaphor understanding differs from general VQA: the implied meaning is rarely explicit in pixels and instead emerges from the compositional interaction of visual elements together with social intent and culture-specific background. We identify missing context, namely conventions already in a model's weights that single-pass inference leaves unused and external facts absent from the weights, as a failure mode of multimodal large language models (MLLMs). We formalize Contextual Alignment as inference over a latent context: selecting background knowledge relevant to the image's composition and useful for inferring its implication. We then propose Let Androids Dream (LAD), a training-free framework that operationalizes contextual alignment through test-time computation: (1) Perception extracts compositional visual structure, (2) Search adaptively acquires context from parametric knowledge or web search, and (3) Reasoning aligns compositions with context to derive emergent implications. On the bilingual S100 benchmark, LAD raises the lightweight GPT-4o-mini from 44% to 74% (English) and from 42% to 52% (Chinese) Multiple-Choice Question (MCQ) accuracy, on par with the closed-book GPT-5.4 in English, and from 2.98 to 4.02 and from 3.36 to 3.66 on Open-Style Questions (OSQ). LAD improves all five backbones we test, including the open-source Qwen2.5-VL-7B (+18 MCQ and +1.30 OSQ points in English) and Gemini-3.0-Pro, where it obtains the highest OSQ scores (4.30 and 4.46), and its gains hold on the full II-Bench and CII-Bench. Adding other search tools raises MCQ accuracy in five of six cases but changes OSQ scores by -0.48 to +0.01, whereas LAD's search stage improves both, suggesting that how context is acquired matters beyond access to search. LAD with web search also improves MMMU, SeedBench, and MMStar. We open-sourced all code and datasets at https://ming-zch.github.io/lad.
