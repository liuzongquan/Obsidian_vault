---
title: "SKILL.PNG: Learning Agent Skills in Pixel Space"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26296"
tags: ["SKILL.PNG", "图像技能", "VLM Agent"]
---

# SKILL.PNG: Learning Agent Skills in Pixel Space

提出SKILL.PNG，用梯度优化技能图像像素，兼容任意VLM并可集成迁移；16个设置中9个优于前沿LLM文本技能且token更少。

[阅读原文](https://arxiv.org/abs/2611.26296)

## 内容

arXiv:2611.26296v2 Announce Type: replace-cross
Abstract: AI agents are commonly specialized for new tasks and domains using skills, i.e. natural language instructions placed in their context. However, the discrete nature of textual skills prevents continuous optimization. Gradient-based approaches such as finetuning, on the other hand, are typically model-specific, preventing skill transfer across different agents. Since many agents today are built on vision-language models (VLMs), we can address these limitations by introducing Skill$.$png: a method for obtaining skill-like image inputs whose pixels are optimized with gradient descent through the vision encoder of a frozen VLM. Image skills are compatible with any VLM, and a single image can be optimized jointly for an ensemble of models. We show that Skill$.$png significantly outperforms state-of-the-art textual skills optimized using frontier LLMs in 9 of 16 settings (across 4 VLMs and 4 benchmarks) while requiring only 64 to 256 image tokens instead of roughly 900 to 2000 text tokens at inference time. Hybrid skills, i.e. text and image skills jointly optimized, further improve agent performance. Moreover, an image optimized with an ensemble of VLMs can successfully transfer across the models in the ensemble. Skill$.$png thus presents the first agent skill that can be optimized with gradient descent while retaining transfer benefits of text skills. Our code is available at: https://github.com/omseeth/skill.png
