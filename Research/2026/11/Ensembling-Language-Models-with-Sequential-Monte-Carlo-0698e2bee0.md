---
title: "Ensembling Language Models with Sequential Monte Carlo"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.05432"
tags: ["语言模型集成", "SMC", "字节空间"]
---

# Ensembling Language Models with Sequential Monte Carlo

把LM集成视为推断问题，提出共享字节空间的SMC算法，乘积式共识优于概率平均。

[阅读原文](https://arxiv.org/abs/2603.05432)

## 内容

arXiv:2603.05432v2 Announce Type: replace-cross
Abstract: Combining the predictions of multiple models is one of the most effective strategies in machine learning. Thus, it is only natural to investigate the ensembling of language models (LMs). However, because LMs define distributions over strings, a proper ensemble requires aggregating predictions at the string level, which requires a computation that is generally intractable. In this work, we cast LM ensembling as an inference problem and propose the deployment of sequential Monte Carlo (SMC), an appropriate approximate inference scheme. Concretely, we introduce a unified framework for composing multiple LMs into ensemble distributions parameterized by a broad family of aggregation functions. To sample from these distributions, we introduce an SMC algorithm that operates in a shared byte space, enabling ensembles of models with mismatching vocabularies and consistent sampling in the limit. We evaluate a range of ensembles across prompt and model combinations for various text generation tasks, finding that consensus-seeking strategies such as the product consistently outperform probability averaging, and that better posterior approximations can yield better ensemble performance.
