---
title: "MarrBench: Can Multimodal Agents Solve Classic Vision Tasks?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38006"
tags: ["MarrBench", "多模态智能体", "经典视觉"]
---

# MarrBench: Can Multimodal Agents Solve Classic Vision Tasks?

发布MarrBench要求智能体写程序完成54项经典视觉任务，Gemini 4 Argon以65.2分领先。

[阅读原文](https://arxiv.org/abs/2611.38006)

## 内容

arXiv:2611.38006v1 Announce Type: cross
Abstract: Multimodal agents increasingly do visual work, yet their vision is evaluated by answering questions about images or by computing results with operators and pretrained models, which credits a stated answer or the tools rather than the agent's own perception. We introduce MarrBench, which poses classic vision tasks to generalist agents under one rule: the image reaches only the model's vision encoder, and the result map must be drawn by a program the agent writes, re-executed without images and scored against hidden ground truth. The suite comprises 54 tasks in eight families: detecting edges and restoring strokes; grouping pixels into parts and instances; separating surfaces, reflectance, and illumination; inferring occluded structure; estimating motion and cross-frame correspondence; restoring warped or degraded images; parsing layouts and graphics; and extracting structures from scientific imagery. Each task is scored by two to five checkpoints with fixed task-specific weights that prioritize the defining pixel geometry of dense outputs. Across ten high-effort multimodal models, Gemini 4 Argon leads with 65.2/100, followed by Claude Opus 5.5 and GPT-6.1 Sol at 60.2. Every model earns 14.0--36.4 points more coarse- than pixel-level credit within the same tasks, so recognition remains substantially easier than pixel delineation.
