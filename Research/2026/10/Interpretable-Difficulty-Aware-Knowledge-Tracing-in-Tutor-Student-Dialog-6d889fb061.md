---
title: "Interpretable Difficulty-Aware Knowledge Tracing in Tutor-Student Dialogues"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.01097"
tags: ["知识追踪", "项目反应理论", "难度建模"]
---

# Interpretable Difficulty-Aware Knowledge Tracing in Tutor-Student Dialogues

基于LLM的对话知识追踪框架，用IRT把输出映射为学生能力与题目难度，取得更优且可解释的预测。

[阅读原文](https://arxiv.org/abs/2605.01097)

## 内容

arXiv:2605.01097v2 Announce Type: replace-cross
Abstract: Recent advances in large language models (LLMs) have led to the development of AI-powered tutoring systems that provide interactive support via dialogue. To enable these tutoring systems to provide personalized support, it is essential to assess student performance at each turn, motivating knowledge tracing (KT) in dialogue settings. However, existing dialogue-based KT approaches often ignore question difficulty modeling and rely on opaque latent representations from LLMs, hindering accurate and interpretable prediction. In this work, we propose an interpretable difficulty-aware conversational KT framework built upon LLMs, which explicitly models students' abilities and the difficulty of tutor-posed tasks at each turn. The framework incorporates the original textual question and the next tutor-posed task to estimate the student's knowledge state and the difficulty of the upcoming turn. Furthermore, it integrates Item Response Theory to map LLM's outputs into student ability and question difficulty parameters, enabling interpretable prediction of student performance grounded in cognitive theories of learning. We evaluate the framework on two tutor-student dialogue datasets. Both quantitative and qualitative results show that our framework outperforms existing KT baselines, meanwhile generating interpretable outputs consistent with cognitive theory.
