---
title: "PACT: Certifying What Is Written in Parallel Decoding of Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04152"
tags: ["PACT", "并行解码", "扩散语言模型"]
---

# PACT: Certifying What Is Written in Parallel Decoding of Diffusion Language Models

提出先采样再认证的免训练提交规则，在LLaDA与Dream系列上以更少前向次数达到已发布解码器质量。

[阅读原文](https://arxiv.org/abs/2611.04152)

## 内容

arXiv:2611.04152v1 Announce Type: new
Abstract: Parallel decoding speeds up masked diffusion language models by writing several tokens per forward pass. Published commit rules choose these tokens by testing the predicted distributions. Under sampling the written tokens are drawn, and these tests do not see them. We find that answer quality follows the reliability of the tokens actually written. An answer's log probability splits into this reliability and the dependence within each step. We propose PACT, a training-free commit rule that draws the tokens first, certifies the set it will write and spaces the positions of each step apart. This certificate holds at every temperature, and we show that no rule with the same guarantee commits more positions. Experiments use four models of the LLaDA and Dream families and HumanEval, MBPP, GSM8K, MATH500 and IFEval benchmarks. PACT reaches the quality of published commit rules with fewer forward passes. Spacing removes positions from each step, yet it usually lowers the total cost because later steps then write more tokens. At the same speed, published decoders also write a word twice in a row far more often than PACT. These results suggest that commit rules should certify the tokens they write. Code is available at https://github.com/LiZaiyuan0619/PACT.
