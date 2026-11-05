---
title: "Ekka: Automated Diagnosis of Silent Errors in LLM Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.04594"
tags: ["Ekka", "静默错误", "LLM推理"]
---

# Ekka: Automated Diagnosis of Silent Errors in LLM Inference

提出Ekka自动诊断LLM推理静默错误，通过对比中间执行状态达到80% pass@1诊断率。

[阅读原文](https://arxiv.org/abs/2606.04594)

## 内容

arXiv:2606.04594v2 Announce Type: replace-cross
Abstract: LLM serving frameworks are quickly evolving with a complex software stack and a vast number of optimizations. The rapid development process can introduce silent errors where output quality silently degrades without any explicit error signals. Diagnosing silent errors is notoriously difficult due to the substantial semantic gap between the high-level symptoms and the low-level root causes. We observe that diagnosis of silent errors can be effectively framed as a differential debugging problem by leveraging the existence of semantically correct reference implementations. We propose Ekka, an automated diagnosis system that identifies root causes by systematically aligning and comparing intermediate execution states between a target and a reference framework. We constructed a benchmark of real-world silent errors from popular serving frameworks, where Ekka shows 80% pass@1 diagnosis accuracy and 88% pass@5 diagnosis accuracy, outperforming state-of-the-art systems. Ekka also diagnoses 4 new silent errors from serving frameworks, all of which have been confirmed by the developers.
