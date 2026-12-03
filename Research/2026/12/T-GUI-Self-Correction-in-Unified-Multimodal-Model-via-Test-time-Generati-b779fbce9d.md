---
title: "T-GUI: Self-Correction in Unified Multimodal Model via Test-time Generation--Understanding Interaction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.18639"
tags: ["T-GUI", "自校正", "多模态生成"]
---

# T-GUI: Self-Correction in Unified Multimodal Model via Test-time Generation--Understanding Interaction

提出T-GUI自校正框架，以图像编辑为桥梁将统一多模态模型的理解能力迭代注入生成，在TIIF-Bench上短/长提示分别提升1.45/4.57分。

[阅读原文](https://arxiv.org/abs/2509.18639)

## 内容

arXiv:2509.18639v4 Announce Type: replace
Abstract: Recent works have made notable advancements in enhancing the image generation of the Unified multimodal model (UMM) at test time. However, prompt-based methods typically factorize the pipeline into "understanding-then-generation", with understanding limited to prompt refinement before image generation. In this work, we propose the Test-time Generation-Understanding Interaction (T-GUI), a self-correction framework that harnesses the robust understanding capabilities of the UMM to reinforce its performance in image generation. The core idea is to iteratively incorporate understanding-driven guidance and self-verification into the generation process. To achieve this, we introduce "Image Editing" as a bridge to infuse understanding into the generation process. Initially, we verify the generated image and incorporate the understanding of the UMM into the editing instructions. We then use these instructions to edit the generated image. Our T-GUI shows an overall score improvement of 1.45 points with short prompts and 4.57 points with long prompts on TIIF-Bench relative to the same BAGEL backbone.
