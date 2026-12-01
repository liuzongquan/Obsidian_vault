---
title: "Offline Cross-Tokenizer Distillation on a UTF-8 Byte Clock at Zero Teacher VRAM"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39489"
tags: ["跨分词器蒸馏", "UTF-8字节", "零教师显存"]
---

# Offline Cross-Tokenizer Distillation on a UTF-8 Byte Clock at Zero Teacher VRAM

提出基于UTF-8字节对齐的离线跨分词器隐状态蒸馏，教师显存为零，GPT-2困惑度从150.06降至134.76。

[阅读原文](https://arxiv.org/abs/2611.39489)

## 内容

arXiv:2611.39489v1 Announce Type: cross
Abstract: Cross-tokenizer knowledge distillation (CTKD) transfers knowledge across incompatible vocabularies, yet logit methods require online teacher GPU memory or large cached logit tables. We study offline hidden-state distillation on a UTF-8 byte clock at 0.00 GiB teacher VRAM and zero inference overhead, comparing discrete boundary alignment (StepAlign, $H=0$) against causal Laplace-Fourier wave smoothing (WaveDistill, $H>0$) across 98 controlled runs plus a 32-byte zero-overlap test split. Distilling three quantized teachers (Llama-3.2-3B, Gemma-4-E4B, DeepSeek-R1-Qwen-14B) into 86.7M GPT-2 (50K) and 54.7M byte-level (260) students yields three findings. First, centered top-64 PCA modes in group-32 INT4 (110 B/tok; 7.05x smaller than INT8-256, 1.76x smaller than uncompressed Top-32 logits) lower 3-seed GPT-2 perplexity from $150.06 \pm 1.08$ (CE-only) to $134.76 \pm 0.40$ (Welch $p = 5.05 \times 10^{-4}$; fresh test $150.42 \to 134.49$, BPB Welch $p = 3.68 \times 10^{-4}$), beating offline ULD, tuned BLD, regularized CE-only, and five non-pretrained controls. Across 3 seeds, a same-tokenizer GPT-2-124M teacher ($137.11 \pm 0.66$) recovers 84.6% of this gain (87%-89% within-batch), while cross-tokenizer Llama-3.2-3B adds $-2.35$ PPL (Welch $p = 0.010$, despite tokenizer mismatch and lower retained PCA variance). Second, within-batch factorization isolates PCA truncation ($256 \to 64$, $-3.09$ PPL) as the accuracy driver while INT4 is lossless ($p = 0.52$). Third, an exact intra-word phase identity and DC mean-cone analysis explain why simpler discrete StepAlign matches or beats continuous wave smoothing without custom CUDA kernels. Code/logs: https://github.com/pavankomireddy/wavedistill
