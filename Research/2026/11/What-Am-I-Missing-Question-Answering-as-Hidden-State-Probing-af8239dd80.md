---
title: "What Am I Missing? Question-Answering as Hidden State Probing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.31561"
tags: ["隐藏状态探针", "提问干预", "自一致性"]
---

# What Am I Missing? Question-Answering as Hidden State Probing

用学生-教师提问设置训练隐藏状态探针预测轨迹正确性，发现诊断能力与纠错能力存在明显差距。

[阅读原文](https://arxiv.org/abs/2605.31561)

## 内容

arXiv:2605.31561v2 Announce Type: replace
Abstract: The study of test-time reasoning in large language models (LLMs) has attracted increasing interests due to its profound impact on many tasks, with early work tracing back to approaches such as chain-of-thought reasoning. The basic mechanism underlying the test-time reasoning process, however, is still under-studied: from the same input prompt, and even the same partial solution, LLMs can produce varied answers if sampled multiple times. In this paper, we leverage question-asking as an inference-time intervention that articulates information about the model's hidden state. Specifically, we present a student-teacher setting where a student asks questions to a teacher. We train a probe on the student's hidden state before and after asking a question and find it is predictive of the trajectory's final correctness, even before generating the teacher's answer. This suggests there is a meaningful signal from the self-diagnosis that occurs during question generation rather than information transfer from the teacher. We then frame question-asking as a sequential decision problem, using this probe as a quality score, and define a gating policy to ask questions that maximize likelihood of correctness. We find that the success of question-asking as an intervention is largely dependent on the model's self-consistency. Our empirical results show a gap between detection and recovery; while our gating policy captures model correctness and uncertainty, interventions are equally likely to harm correct trajectories as they are to recover incorrect ones. This gap between diagnosis and correction has broader implications on language models' capacity for self-refinement under uncertainty.
