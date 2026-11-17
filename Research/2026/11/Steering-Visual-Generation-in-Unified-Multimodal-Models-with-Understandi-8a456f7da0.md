---
title: "Steering Visual Generation in Unified Multimodal Models with Understanding Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.05781"
tags: ["UNO", "统一多模态模型", "理解监督"]
---

# Steering Visual Generation in Unified Multimodal Models with Understanding Supervision

提出理解导向后训练UNO，用描述与视觉回归目标把理解信号作为监督引导生成表征，提升图像生成与编辑。

[阅读原文](https://arxiv.org/abs/2605.05781)

## 内容

arXiv:2605.05781v2 Announce Type: replace
Abstract: Unified multimodal models are envisioned to bridge the gap between understanding and generation. Yet, to achieve competitive performance, state-of-the-art models adopt largely decoupled understanding and generation components. This design, while effective for individual tasks, weakens the connection required for mutual enhancement, leaving the potential synergy empirically uncertain. We propose to explicitly restore this synergy by introducing Understanding-Oriented Post-Training (UNO), a lightweight framework that treats understanding not only as a distinct task, but also a direct supervisory signal to steer generative representations. By incorporating objectives that encode semantic abstraction (captioning) and structural details (visual regression), we enable effective gradient flow from understanding to generation. Extensive experiments on image generation and editing demonstrate that understanding can serve as an effective catalyst for generation.
