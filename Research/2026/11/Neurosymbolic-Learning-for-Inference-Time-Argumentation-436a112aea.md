---
title: "Neurosymbolic Learning for Inference-Time Argumentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.20098"
tags: ["神经符号", "论证推理", "三值验证"]
---

# Neurosymbolic Learning for Inference-Time Argumentation

提出推理时论证框架ITA，用形式论证语义指导LLM生成并打分正反论证，输出真/假/不确定三值可核查判定。

[阅读原文](https://arxiv.org/abs/2605.20098)

## 内容

arXiv:2605.20098v3 Announce Type: replace
Abstract: Claim verification is an important problem in high-stakes settings, including health and finance. When information underpinning claims is incomplete or conflicting, uncertain answers may be more appropriate than binary true or false classifications. In all cases, faithful explanations of the considerations determining the final verdict are crucial. We introduce inference-time argumentation (ITA), a trainable neurosymbolic framework for ternary claim verification in which a formal argumentation semantics giving the strength of claims and arguments is used both (i) to guide LLM training as models learn to generate arguments for and against claims and assign them base scores (representing intrinsic strengths) and (ii) to compute ternary (true/false/uncertain) predictions from generated, scored arguments. As a result, at training time, argument generation and scoring can be optimised according to the quality of the induced argumentative predictions. Moreover, at inference time, the final prediction is faithful, by construction, to the arguments and scores determining the verdict, rather than being justified by a potentially unfaithful post-hoc reasoning trace as in conventional reasoning models. We finally show that, on two datasets for ternary claim verification, ITA improves upon argumentative baselines and can perform competitively against non-argumentative direct-prediction baselines, while providing verdicts that are computed deterministically from explicit, inspectable argumentative structures. Our code, models and data are available at https://github.com/CLArg-group/inference-time-argumentation.
