---
title: "Shortcuts or Memorisation? Revisiting Data Corruption in Natural Language Understanding with Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.16843"
tags: ["数据扰动", "NLI捷径", "污染检测"]
---

# Shortcuts or Memorisation? Revisiting Data Corruption in Natural Language Understanding with Large Language Models

用八个LLM与微调编码器重做扰动实验，发现熟悉基准上的鲁棒性来自数据集捷径而非记忆。

[阅读原文](https://arxiv.org/abs/2611.16843)

## 内容

arXiv:2611.16843v2 Announce Type: replace
Abstract: Pre-trained encoders fine-tuned on natural language inference (NLI) and other language understanding tasks keep much of their accuracy after the input is perturbed, e.g. by removing all nouns or shuffling the words. Does the same hold for large language models (LLMs), and if so, is it because they have seen the benchmarks during pre-training? In this paper we revisit these perturbation experiments with eight LLMs alongside fine-tuned encoders on GLUE and the three rounds of ANLI. Regardless of model size, every system that answers directly retains 36-72% of its above-chance performance without nouns on MNLI compared to only 14-29% on ANLI. Only a model that reasons before answering departs from this pattern. We also check contamination indicators (including exact $n$-gram counts in the public pre-training data of two of the models) and find no link between exposure and robustness. Our strongest evidence comes from 368 new, human-validated items that none of the models can have seen. All eight LLMs keep more of their performance without nouns on items written in MNLI's style than on items written without its cues. When the perturbation instead removes the function words carrying such cues, this advantage reverses. In light of these results, we argue that robustness to perturbation on familiar NLI benchmarks reflects dataset shortcuts rather than memorisation, and tells us more about the benchmark than about the model.
