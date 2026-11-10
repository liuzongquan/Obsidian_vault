---
title: "Simple Test-Time Refinement for Plot-to-Code Generation via Visual-Code Diagnostics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10840"
tags: ["图表转代码", "测试时细化", "视觉诊断"]
---

# Simple Test-Time Refinement for Plot-to-Code Generation via Visual-Code Diagnostics

提出视觉代码诊断框架，对图表转代码进行测试时迭代细化，跨生成器提升生成质量。

[阅读原文](https://arxiv.org/abs/2611.10840)

## 内容

arXiv:2611.10840v1 Announce Type: new
Abstract: Plot-to-code generation has been greatly advanced by recent multimodal large language models (MLLMs). However, existing studies mainly focus on one-pass generation or iterative sampling guided by verifier-based filtering, which does not align with the typical human programming workflow of generate first, then iteratively error-location and fix. This naturally motivates a test-time refinement paradigm for plot-to-code generation. In this work, we present the first study on plot-to-code generation via iterative test-time refinement. We propose a Visual-Code Diagnostics framework that enables refinement through visual feedback from source code. Specifically, we first categorize generation errors into four coarse-grained types, and then train lightweight discriminators to recognize and localize these errors based on the rendered visual outputs and corresponding code. Unlike traditional compiler- or debugger-based verification, our approach performs iterative refinement guided by one diagnostics system, enabling more effective semantic and visual correction during test time. Extensive experiments demonstrate that our method consistently improves generation quality across diverse generators and significantly outperforms strong test-time scaling baselines.
