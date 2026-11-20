---
title: "Reasoning-Trace Analysis Using Large Language Models for Interpretable Q-Matrix Construction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26422"
tags: ["推理轨迹", "Q矩阵", "认知诊断"]
---

# Reasoning-Trace Analysis Using Large Language Models for Interpretable Q-Matrix Construction

提出推理轨迹分析框架，用LLM的CoT步骤重建和检查Q矩阵题目-属性指派，提升可解释性。

[阅读原文](https://arxiv.org/abs/2611.26422)

## 内容

arXiv:2611.26422v1 Announce Type: new
Abstract: Large language models (LLMs) can generate Q-matrices for diagnostic classification models that approximate expert specifications, but evaluations have focused on the final matrices, leaving the basis of individual item-attribute assignments unexamined. This opacity limits the responsible use of AI in measurement. We propose Reasoning-Trace Analysis (RTA), a framework in which an LLM generates attribute-labeled reasoning steps through chain-of-thought (CoT) prompting and these steps are analyzed to reconstruct, compare, and inspect each assignment. RTA is intended to supplement expert review and empirical validation. In a simulation study with perturbed fraction subtraction items, four LLMs recovered the required attributes and withheld attributes the items did not require. In an empirical study with 11 fraction subtraction items, responses from 536 examinees, four LLMs, up to three temperatures, and 100 replications per condition, CoT-derived Q-matrices overlapped substantially with the reference Q-matrix (mean overlap .809) but less than directly generated Q-matrices (.877), and they varied more across replications. Inspection of the traces linked disagreements to item-type coding, labeling rules, and how operations were expressed as steps. Q-matrices with similar overlap differed in fit to examinee responses. RTA provides inspectable evidence that matrix-level agreement and fit do not.
