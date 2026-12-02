---
title: "ELF-R: Extending Continuous Diffusion Language Models to Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.29102"
tags: ["扩散语言模型", "ELF-R", "数学推理"]
---

# ELF-R: Extending Continuous Diffusion Language Models to Reasoning

提出ELF-R将连续扩散语言模型扩展到推理，GSM8K pass@1达55.96%并提升MATH-500。

[阅读原文](https://arxiv.org/abs/2609.29102)

## 内容

arXiv:2609.29102v4 Announce Type: replace
Abstract: Fully continuous diffusion language models (dLMs) denoise continuous representations without intermediate discretization, then decode all response tokens in parallel at the final step. Their performance on challenging reasoning tasks remains less established than that of autoregressive (AR) LLMs and masked dLMs. We scale Embedded Language Flows (ELF) to mathematical reasoning and code generation on GSM8K, MATH-500, HumanEval, and MBPP. We introduce ELF-R, which improves learning with representation alignment and entanglement (REPA+REG), where a frozen AR teacher supervises intermediate denoiser features and supplies a global representation that is jointly denoised with the response. ELF-R-L achieves 55.96% pass@1 on GSM8K at 64 network function evaluations (NFE), and 13.39% on MATH-500 and 22.56% on HumanEval at 128 NFE. It outperforms the evaluated comparable-scale dLMs in pass@1 on GSM8K and code, and improves MATH-500 pass@1 from 10.55% for the ELF-L baseline to 13.39% with ELF-R-L. Without few-step training, the same task-specific checkpoints support strong low-NFE performance through early-stop, which decodes an intermediate clean prediction without completing the denoising trajectory. At 16 NFE, ELF-R-L reaches 41.21% HumanEval pass@10, outperforming recent continuous dLMs of comparable scale.
