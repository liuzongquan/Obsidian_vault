---
title: "Acceptance Is Not Speed: Length Inflation in Training-Free Lossy Speculative Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23818"
tags: ["投机解码", "长度膨胀", "有损验证"]
---

# Acceptance Is Not Speed: Length Inflation in Training-Free Lossy Speculative Decoding

发现有损验证使完成长度平均膨胀1.54倍，接受token数不能单独作为解码加速的可靠指标。

[阅读原文](https://arxiv.org/abs/2610.23818)

## 内容

arXiv:2610.23818v1 Announce Type: new
Abstract: Speculative decoding typically characterizes speedup by draft tokens accepted per verification round. Lossless verification preserves the target model's output distribution and thus expected completion length, making this metric a meaningful efficiency proxy. Relaxed (lossy) verification accepts tokens that lossless verification would reject, potentially altering that distribution. We identify a length inflation phenomenon: relaxed verification lengthens completions, primarily by extending reasoning traces, largely offsetting apparent gains in accepted tokens per round. We evaluate existing training-free relaxed verification rules on twelve target-drafter pairs against lossless verification on identical prompts, measuring completion length, verifier rounds, wall-clock time, and task accuracy. At each rule's most relaxed evaluated setting, relaxed verification on average accepts $1.34\times$ as many tokens per round but produces $1.54\times$ longer completions. For rules with higher acceptance lengths, tokens accepted only under relaxed verification tend to have low target-model probability, contributing to length inflation. For rules that reduce verifier rounds, accuracy typically drops substantially. Further analysis traces some failures to continued reasoning that exhausts the budget needed to deliver a final answer. Overall, accepted tokens per round alone is an unreliable measure of decoding speed under relaxed verification. Completion length and verifier rounds must also be reported to assess actual efficiency.
