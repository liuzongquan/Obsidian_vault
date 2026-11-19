---
title: "Operational Proto-Introspection in Looped Language Models: Reading Correctness Before the Answer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.18553"
tags: ["Ouro-RLTT", "原型内省", "AUROC 0.758"]
---

# Operational Proto-Introspection in Looped Language Models: Reading Correctness Before the Answer

在循环语言模型Ouro-RLTT隐藏态上探测推理正确性，合成逻辑任务AUROC达0.758，但实用增益有限。

[阅读原文](https://arxiv.org/abs/2607.18553)

## 内容

arXiv:2607.18553v4 Announce Type: replace-cross
Abstract: Can one tell, while a language model reasons, whether its answer will be right? Looped models are a good place to ask: they run the same layers several times per token, leaving one hidden state per loop for a probe to read. I probe Ouro-RLTT, a 2.6B-parameter looped model, for what these states reveal about how its reasoning will end. I call such information operational proto-introspection: operational because it is defined by what a probe can read, and proto because nothing here shows that the model itself uses it.
In part, yes. Reading the first 48 tokens of reasoning, from answers that state no answer yet, a probe on the hidden states reaches an AUROC of 0.758 on a synthetic logic task, against 0.515 for token confidence. Question difficulty is a rival explanation: on 1,164 further questions, token confidence plus simple features of the question predict about as well. It is not only difficulty: between two answers to the same question, the probe scores the correct one higher 74% of the time. A fine-tuned language model reading the same tokens does about as well. On GSM8K and on a second checkpoint this within-question test is unresolved.
A probe that ranks finished candidate answers is weak at layer 8 on the first loop, much better on the second, and as accurate as the last layers by the third, on four Ouro checkpoints. The direction it reads is largely shared across loops: a probe trained on the last loop reads the first nearly as well as a probe trained there.
The signal helps decide what to do with finished outputs. It improves abstention over surface features and picks correct answers among candidates better than chance, though surface features pick about as well. Once several samples are finished, a baseline that knows their agreement leaves the answer-free probe nothing measurable to add. None of my attempts to use it to make the model generate better answers worked.
