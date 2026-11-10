---
title: "Sentence-Level Attribution for Black-Box Large Language Model Outputs via Energy-Based Surrogates"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.02879"
tags: ["句子级归因", "能量模型", "黑盒归因"]
---

# Sentence-Level Attribution for Black-Box Large Language Model Outputs via Energy-Based Surrogates

提出基于能量模型代理的句子级归因解释器，在纯黑盒文本生成条件下运行时无需调用目标API即可估计提示句影响。

[阅读原文](https://arxiv.org/abs/2608.02879)

## 内容

arXiv:2608.02879v2 Announce Type: replace
Abstract: The widespread adoption of proprietary Large Language Models (LLMs) via closed APIs poses an interpretability challenge. While white-box and gray-box (logit-dependent) attribution methods require internal model access, post-hoc attribution under a strictly black-box, text-only generative regime remains largely unexplored. To address this, we propose a model-agnostic, post-hoc attribution interpreter operating at the sentence level. We first train a transformer-based Energy-Based Model (EBM) as a surrogate to score the consistency between prompt and response sentences based on observed LLM generations. To prevent energy collapse and avoid a focus on superficial artifacts, we design contrastive negative samplers that evaluate partial counterfactual dependencies across prompt and response segments. This learned energy landscape then guides the training of a lightweight interpreter network. After model-specific training, the interpreter operates as a standalone tool; it estimates the influence of prompt sentences on a user-specified output sentence without requiring runtime API queries to the target LLM. Comprehensive experiments demonstrate that our EBM surrogate captures nuanced generative dependencies beyond surface-level heuristics, while the interpreter achieves competitive attribution quality with parameter-efficient, $\mathcal{O}(1)$ inference.
