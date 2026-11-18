---
title: "LUTBench: Benchmarking Text-Driven Photographic Look Transfer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23113"
tags: ["LUTBench", "色彩迁移", "3D LUT"]
---

# LUTBench: Benchmarking Text-Driven Photographic Look Transfer

论文发布LUTBench，用91个3D LUT和45.5万对图像统一评测文本驱动照片调色，比较16种方法。

[阅读原文](https://arxiv.org/abs/2611.23113)

## 内容

arXiv:2611.23113v1 Announce Type: new
Abstract: Photographic color grading shapes the tone and color of a photograph to achieve a desired look. Text-driven photographic look transfer lets users specify these adjustments in natural language, with the goal of reproducing the requested look across photographs while preserving their content. However, prior research on text-driven color grading uses different datasets, text instructions, target definitions, and metrics. These differences make it difficult to compare how faithfully the methods reproduce the same look. To compare methods under a shared protocol, we introduce LUTBench. We collect 91 three-dimensional lookup tables (3D LUTs) and define one photographic look per LUT with a specified input conversion. Applying these looks to 5,000 MIT-Adobe FiveK photographs produces 455,000 input-target image pairs with reproducible target images. For each look, we use templates to turn measured tone and color changes on fixed color samples into candidate clauses. We use training image measurements to verify applicable clauses before composing the text description. The evaluation measures target fidelity, tests sensitivity to predefined input conversions, and separates generalization to unseen looks from reproduction of seen looks on new photographs. Across 16 methods, stronger text alignment does not guarantee target fidelity. However, most supervised variants improve fidelity on both seen and unseen looks.
