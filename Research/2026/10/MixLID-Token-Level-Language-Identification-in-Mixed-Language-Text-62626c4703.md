---
title: "MixLID: Token-Level Language Identification in Mixed-Language Text"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16601"
tags: ["MixLID", "语言识别", "混合语言"]
---

# MixLID: Token-Level Language Identification in Mixed-Language Text

提出MixLID token级语言识别模型，支持111种语言-文字组合，混合语言识别优于基线。

[阅读原文](https://arxiv.org/abs/2610.16601)

## 内容

arXiv:2610.16601v1 Announce Type: cross
Abstract: Processing multilingual text requires both identifying a broad range of languages and distinguishing the language of each token in inputs containing multiple languages. We introduce MixLID, a token-level language identification model supporting 111 language-script combinations. MixLID follows a two-stage training process: it first learns to distinguish individual languages using the language labels of monolingual examples, then continues training on mixed-language data. The second stage uses concatenated examples from existing code-switching data alongside augmented examples created through word substitution based on correspondences between English source words and loanwords. For monolingual identification, MixLID outperforms all baselines in both accuracy and macro F1 on four benchmarks within the language coverage shared with each baseline. For mixed-language identification, it outperforms the baselines in identifying the language of individual tokens on every evaluated language pair. MixLID achieves high performance across a broad range of languages in both monolingual and mixed-language settings. The model is publicly available at https://huggingface.co/nlpai-lab/MixLID.
