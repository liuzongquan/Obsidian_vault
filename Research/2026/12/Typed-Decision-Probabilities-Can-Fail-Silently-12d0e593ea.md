---
title: "Typed Decision Probabilities Can Fail Silently"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40528"
tags: ["决策概率", "API可靠性", "校准"]
---

# Typed Decision Probabilities Can Fail Silently

检验类型化决策概率的三条假设，发现部分系统的阈值决策不如基率，且更优问题类型会随任务与版本翻转。

[阅读原文](https://arxiv.org/abs/2611.40528)

## 内容

arXiv:2611.40528v1 Announce Type: cross
Abstract: Typed decision APIs let a program ask a language model a yes/no question (a Boolean) or a multiple-choice question (a Choice) and get back a probability for each answer, which developers threshold to make decisions. A developer who does this may rely on three assumptions: acting on these probabilities beats ignoring the input and using the base rate; once measured, the more accurate question type stays the more accurate one on a new task, model version and run; and a check or fix that works on test questions with known answers also works on the developer's own task. We ask whether reliability measured in one setting carries over to the next, testing each assumption on 13 released systems, on synthetic tasks where the correct probability is known and on human judgments from ChaosNLI. Each assumption fails on some systems. On the main synthetic tasks, for 3 of the 13 systems, one of them a hosted service, decisions from either question type are measurably wrong more often than decisions from the base rate. For some systems the more accurate type changes from one task to another, and for one hosted service it reverses between runs under the same model name. Answers to per-option questions that sum far from one must be inaccurate, but choosing between per-option yes/no and two-way questions by this sum does not measurably improve on always using yes/no. A fix that rebuilds the Choice from the Booleans helps on synthetic bags of colored tokens but makes some systems worse on human judgments, where fitting to labeled data helps. Every probability returned is well-formed, so none of these failures shows in a single answer. Developers should measure the question type they use on their own task, and measure it again when the model version or the run changes.
