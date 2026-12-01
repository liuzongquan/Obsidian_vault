---
title: "HalluWord: A Benchmark for Word-Level Detection of Self-Generated Hallucinations in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40884"
tags: ["HalluWord", "幻觉检测", "视觉语言模型"]
---

# HalluWord: A Benchmark for Word-Level Detection of Self-Generated Hallucinations in Vision-Language Models

发布HalluWord，含6个VLM的91,869条词级幻觉标注，支持跨模型检测器复用评估。

[阅读原文](https://arxiv.org/abs/2611.40884)

## 内容

arXiv:2611.40884v1 Announce Type: new
Abstract: Differences in internal representations, tokenization, and native error patterns hinder hallucination detector reuse across vision-language models (VLMs). Training a separate detector for each model incurs additional word-level annotation costs. We introduce HalluWord, a dataset of 91,869 usable native responses from six heterogeneous VLMs with word-level hallucination annotations. HalluWord provides training data and an evaluation benchmark of 1,500 shared image--question pairs from five datasets, comprising 9,000 responses across ten question categories with balanced AI-generated and non-AI-generated images. Responses remain unmodified, preserving each model's naturally occurring hallucinations. The benchmark supports both probe-based and VLM-based detection, with per-model evaluation and protocols for assessing transfer without target hallucination labels. We explore two cross-model approaches: OmniProbe aligns heterogeneous representations to reuse a frozen source probe, while OmniDetect uses a shared post-trained external VLM to localize hallucinated words. HalluWord provides a common testbed for fine-grained hallucination detection and cross-model detector reuse. https://github.com/Spell-shi/HalluWord
