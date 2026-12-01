---
title: "Learning from the Self-future: On-policy Self-distillation for dLLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.18195"
tags: ["d-OPSD", "扩散LLM", "在线自蒸馏"]
---

# Learning from the Self-future: On-policy Self-distillation for dLLMs

提出首个面向扩散语言模型的在线自蒸馏d-OPSD，用自生成答案作后缀条件与步骤级监督，优化步数仅RLVR的10%。

[阅读原文](https://arxiv.org/abs/2606.18195)

## 内容

arXiv:2606.18195v3 Announce Type: replace
Abstract: On-policy self-distillation (OPSD) has proven effective for post-training large language models (LLMs), yet its application to diffusion LLMs (dLLMs) remains unexplored. Existing OPSD methods are inherently autoregressive-centric. They inject privileged information via left-to-right prefix conditioning with token-level divergence supervision, a design that fundamentally conflicts with the arbitraryorder generation of dLLMs. We introduce d-OPSD, the first OPSD framework tailored for dLLMs. Our approach makes two core contributions. First, we reframe self-teacher construction by using self-generated answers as suffix conditioning, enabling the student model to learn from "self future-experience" rather than privileged prefixes. Second, we shift supervision from token-level to step-level, aligning training with the iterative denoising process of dLLMs. Experiments across four reasoning benchmarks show that d-OPSD consistently outperforms RLVR and SFT baselines with superior sample efficiency, requiring only around 10% of the optimization steps by RLVR and opening a promising pathway for dLLM posttraining. The code is available at https://github.com/xingzhejun/d-OPSD.
