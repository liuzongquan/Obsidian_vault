---
title: "Generate, Align, and Restore: MLLM-Empowered Diffusion for Generalizable Low-light Image Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19285"
tags: ["MrLIE", "低光增强", "MLLM扩散"]
---

# Generate, Align, and Restore: MLLM-Empowered Diffusion for Generalizable Low-light Image Enhancement

MrLIE用MLLM生成并诊断参考图，结合条件扩散与结构锚定注入，实现无监督低光图像增强。

[阅读原文](https://arxiv.org/abs/2611.19285)

## 内容

arXiv:2611.19285v1 Announce Type: new
Abstract: Low-light image enhancement (LLIE) is essential to numerous vision applications operating under adverse illumination. Despite substantial advances, real-world nighttime enhancement remains challenging due to the scarcity of strictly aligned day-night pairs and complex degradations involving extreme darkness and heterogeneous artificial light sources, leading to fragile generalization. To overcome these challenges, we propose MrLIE (MLLM-empowered reference Low-light Image Enhancement), a novel reference-based unsupervised LLIE framework that synergizes the generative and reasoning capabilities of multimodal large language models (MLLMs) with conditional diffusion. MrLIE employs the MLLM as a high-fidelity reference synthesizer and diagnostic critic, iteratively generating, diagnosing, and correcting normal-light references directly from degraded nighttime observations. Based on this, our method governs the enhancement process through two complementary mechanisms, in which a confidence offset module rectifies spatial-geometric inconsistencies for reference reliability and a structure-anchored injection scheme harmonizes aligned reference cues, low-light structural constraints, and ControlNet additive anchoring during the denoising process. Extensive experiments on diverse benchmarks demonstrate that MrLIE achieves superior perceptual quality, natural appearance, and robust generalization.
