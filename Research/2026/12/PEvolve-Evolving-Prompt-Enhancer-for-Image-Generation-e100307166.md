---
title: "PEvolve: Evolving Prompt Enhancer for Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38135"
tags: ["PEvolve", "提示增强", "图像生成"]
---

# PEvolve: Evolving Prompt Enhancer for Image Generation

提出自进化提示增强框架PEvolve，用生成反馈演化改写技能库且模型权重全冻结，多类任务稳定提升。

[阅读原文](https://arxiv.org/abs/2611.38135)

## 内容

arXiv:2611.38135v1 Announce Type: new
Abstract: Prompt enhancement rewrites user requests to improve image quality and adherence to user intent. Existing prompt enhancers often rely on supervised fine-tuning on reference rewrites or reinforcement learning with scalar rewards. However, these supervisory signals provide limited explicit guidance on how rewriting strategies affect generation outcomes or how to derive general rewriting strategies from generation feedback across different requests. We introduce PEvolve, a self-evolving prompt-enhancement framework that uses generation feedback to evolve general rewriting skills while keeping all model weights frozen. PEvolve incorporates two key components. Hierarchical Comparative Reflection builds on image-level analyses to combine within-group comparison of multiple attempts for the same request with cross-group induction of general strategy updates. Weakness Exploration constructs targeted probes for each candidate skill edit and refines it using generation feedback before validating the updated library. Experiments on infographic, general-object, and knowledge-reasoning tasks show consistent improvements over prompt enhancement with the initial skill library. Further experiments across prompt-enhancement models and image generators also show consistent gains, including configurations with built-in prompt enhancement enabled, supporting the framework's broad adaptability.
