---
title: "DM-Call: Decision-Model-Guided Function Calling with Cumulative Verification Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10977"
tags: ["DM-Call", "函数调用", "验证反馈"]
---

# DM-Call: Decision-Model-Guided Function Calling with Cumulative Verification Feedback

提出DM-Call，用决策模型累积验证反馈迭代修正函数调用，提升准确率。

[阅读原文](https://arxiv.org/abs/2611.10977)

## 内容

arXiv:2611.10977v1 Announce Type: cross
Abstract: Reliable function calling requires Large Language Models (LLMs) to select appropriate functions and generate arguments consistent with user intent. However, syntactically valid calls may still be semantically incorrect due to inappropriate function selection or mismatched arguments. In this paper, we propose Decision-Model-Guided Function Calling (DM-Call), a framework that combines local schema validation with separate decision-model verification of function selection and argument correctness. For rejected candidates, DM-Call accumulates verification probabilities, binary judgments, and schema errors across attempts. A hybrid feedback representation further combines numerical probabilities with verbal correctness labels to guide iterative refinement without executing external tools. Extensive evaluation across BFCL and API-Bank (first-call) demonstrates DM-Call boosts function-calling accuracy versus direct generation, at modest additional cost.
