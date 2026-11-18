---
title: "ASCG: Adaptive Spatial Classifier Guidance for Surgical Concept Suppression in Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20625"
tags: ["ASCG", "扩散安全", "Grad-CAM"]
---

# ASCG: Adaptive Spatial Classifier Guidance for Surgical Concept Suppression in Diffusion Models

论文提出自适应空间分类器引导 ASCG，按需局部抑制扩散模型生成的有害概念。

[阅读原文](https://arxiv.org/abs/2611.20625)

## 内容

arXiv:2611.20625v2 Announce Type: replace
Abstract: While text-to-image (T2I) diffusion models achieve remarkable quality, they risk producing harmful content. Existing safety mechanisms often rely on indiscriminate, global interventions that induce unintended semantic drift and degrade image quality. To address this, we propose Adaptive Spatial Classifier Guidance (ASCG), a necessity-driven framework that employs probabilistic monitoring to activate guidance selectively upon harm detection. By leveraging Grad-CAM for localized suppression, ASCG effectively removes harmful concepts while preserving superior semantic fidelity compared to conventional methods. Furthermore, we overcome the limitations of traditional metrics like NudeNet---which fails to assess semantic integrity---by introducing a VLM-based evaluation framework to provide a fine-grained, robust analysis of both safety and context preservation. Our results demonstrate that ASCG not only balances safety and fidelity but also exhibits remarkable plug-and-play synergy with existing frameworks to establish state-of-the-art performance.
