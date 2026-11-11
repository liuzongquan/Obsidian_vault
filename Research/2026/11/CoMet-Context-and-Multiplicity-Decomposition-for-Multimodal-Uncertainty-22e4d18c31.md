---
title: "CoMet: Context and Multiplicity Decomposition for Multimodal Uncertainty Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.32012"
tags: ["CoMet", "不确定性估计", "多模态大模型"]
---

# CoMet: Context and Multiplicity Decomposition for Multimodal Uncertainty Estimation

提出CoMet将MLLM不确定性分解为上下文项与多解项，用轻量后置模块估计，无需自回归生成或重复采样。

[阅读原文](https://arxiv.org/abs/2606.32012)

## 内容

arXiv:2606.32012v2 Announce Type: replace-cross
Abstract: Uncertainty estimation has been a long-standing challenge in AI models; it amounts to "knowing what you don't know," and metacognition is notoriously difficult even for humans (cf. the Dunning-Kruger effect). Although it is still far from solved even in simpler classification systems, tackling it in multimodal large language models (MLLMs) is becoming increasingly important. Within MLLMs, uncertainty can stem from any of the diverse sources as well as from their relationships, and further can stem from the unbounded answers in the open-ended setting. To tackle the issues, we propose CoMet, an MLLM uncertainty estimation method by decomposing uncertainty into a context-specific term and a multiplicity-specific term. The former captures ambiguity induced by the given context (e.g., task or prompt), while the latter captures how many plausible answers determined by the context remain compatible with the given input. We train a lightweight post-hoc uncertainty module to estimate these quantities, which enables efficient uncertainty estimation without autoregressive answer generation or repeated sampling. Experiments on various open-ended multimodal benchmarks, hallucination detection, and multiple-choice visual question answering benchmarks show that CoMet consistently improves uncertainty estimation over existing baselines while remaining efficient in practice. Code is available at https://github.com/princetonvisualai/comet\_uncertainty
