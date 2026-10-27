---
title: "Learning When to Commit: Schedule Distillation for Fast Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35804"
tags: ["dSpark", "扩散语言模型", "解码加速"]
---

# Learning When to Commit: Schedule Distillation for Fast Diffusion Language Models

提出调度蒸馏框架dSpark学习何时提交token，LLaDA-8B上GSM8K加速10.12倍、Dream-7B加速5.12倍并保持任务性能。

[阅读原文](https://arxiv.org/abs/2610.35804)

## 内容

arXiv:2610.35804v1 Announce Type: new
Abstract: Diffusion large language models (dLLMs) can generate multiple tokens in parallel, but often require many decoding rounds to complete a response. Efficient generation depends not only on which tokens are easy to predict, but also on how committing to them helps predict the remaining positions. A highly predictable token may provide little useful context, while revealing a less predictable token can help several other positions become predictable sooner. We propose dSpark, a new schedule distillation-based framework for learning when to commit tokens for faster diffusion language generation. To achieve this, we construct unmasking schedules that prioritize tokens whose reveal makes other positions easier to predict, reducing uncertainty earlier in decoding. We then distill these schedules into the model to enable faster parallel sampling, with a KL-divergence regularizer to help preserve generation quality. We extensively evaluate our approach across mathematical reasoning and code generation tasks. On GSM8K, our method achieves remarkable 10.12$\times$ and 5.12$\times$ speedups over the various baselines on LLaDA-8B-Instruct and Dream-7B-Instruct, respectively, while maintaining superior task performance. Our code is available at https://github.com/VILA-Lab/dSpark.
