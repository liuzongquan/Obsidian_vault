---
title: "Translate or Simplify First: An Analysis of Cross-lingual Text Simplification in English and French"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.23844"
tags: ["跨语言简化", "英法翻译", "提示策略"]
---

# Translate or Simplify First: An Analysis of Cross-lingual Text Simplification in English and French

论文比较英法跨语言文本简化的五种提示策略，发现直接提示BLEU最高，先译后简在语言特征层面简化度最好。

[阅读原文](https://arxiv.org/abs/2604.23844)

## 内容

arXiv:2604.23844v2 Announce Type: replace
Abstract: Cross-Lingual Text Simplification (CLTS) aims to make content more accessible across languages by simultaneously addressing both linguistic complexity and translation. This study investigates the effectiveness of different prompting strategies for CLTS between English and French using large language models (LLMs). We examine five distinct prompting systems: a direct prompt instructing the LLM to perform both translation and simplification simultaneously, two Composition approaches that either translate-then-simplify or simplify-then-translate within a single prompt, and two decomposition approaches that perform the same operations in separate, consecutive prompts. These systems are evaluated across a diverse set of five corpora of different genres (Wikipedia and medical texts) using seven state-of-the-art LLMs. Output quality is assessed through a multi-faceted evaluation framework comprising automatic metrics, comprehensive linguistic feature analysis, and human evaluation of simplicity and meaning preservation. Our findings reveal that while direct prompting consistently achieves the highest BLEU scores, indicating meaning fidelity, Translate-then-Simplify approaches demonstrate the highest simplicity, as measured by the linguistic features.
