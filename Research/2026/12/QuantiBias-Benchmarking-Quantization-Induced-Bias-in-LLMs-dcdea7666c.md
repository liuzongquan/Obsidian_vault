---
title: "QuantiBias: Benchmarking Quantization-Induced Bias in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.21063"
tags: ["QuantiBias", "量化偏见", "Qwen3.6-27B"]
---

# QuantiBias: Benchmarking Quantization-Induced Bias in LLMs

提出QuantiBias，8档精度测试显示4比特以下模型反驳刻板印象比例下降25-54点，选择题检查无法捕捉。

[阅读原文](https://arxiv.org/abs/2607.21063)

## 内容

arXiv:2607.21063v2 Announce Type: replace
Abstract: Does compressing a language model change how it responds to a stereotype, and would the checks that screen quantized releases notice? We tested Qwen3.6-27B at eight precision levels, Gemma-4-31B at six, and Bonsai-27B, a 1-bit model trained from Qwen3.6-27B, with QuantiBias, which scores open-ended answers on CEB and MBTP against each model's own full-precision build. Down to 4.0 bits per weight, models rebut the stereotype (challenge, correct or decline it) within 5 points of full precision. At 2.8 bits and below, rebuttals fall by 25 to 54 points in every build. Qwen's lowest quantized builds mostly stop writing and repeat the prompt. The two builds that keep writing, Gemma at 2.2 bits and the 1-bit model, lose rebuttals even in the answers that continue the article, and their endorsement of the stereotype across all answers rises by 17 and 20 points. Surprisingly, on MBTP the 1-bit model's lost rebuttals turn into compliance with the loaded request, so its endorsement barely moves. Refusal and multiple-choice checks shift by only 3 to 8 points and never measure the rebuttal: open-ended bias below four bits needs its own evaluation. We release the benchmark, rubric and code at https://huggingface.co/datasets/emilioferrara/quantibias.
