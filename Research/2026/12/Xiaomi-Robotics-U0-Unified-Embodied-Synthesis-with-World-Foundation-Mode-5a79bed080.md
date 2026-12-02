---
title: "Xiaomi-Robotics-U0: Unified Embodied Synthesis with World Foundation Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.11643"
tags: ["Xiaomi-Robotics-U0", "380亿参数", "具身合成"]
---

# Xiaomi-Robotics-U0: Unified Embodied Synthesis with World Foundation Model

小米提出380亿参数多模态自回归模型Xiaomi-Robotics-U0，统一文本生图、具身场景生成与视频生成，在World Arena具身视频生成居首，并将pi_0.5分布外成功率从36.9%提升至63.2%。

[阅读原文](https://arxiv.org/abs/2607.11643)

## 内容

arXiv:2607.11643v2 Announce Type: replace-cross
Abstract: Recent foundation image and video generation models offer strong generalization and controllability, but their direct application to embodied scenarios is limited by requirements for multi-view consistency, geometric coherence, and robot embodiment constraints. Existing methods typically adapt foundation models with limited robot data, often sacrificing visual knowledge acquired during large-scale pre-training. We present Xiaomi-Robotics-U0, a 38-billion-parameter multimodal autoregressive model for unified embodied synthesis. It treats embodied generation as an extension of foundation image and video generation and jointly optimizes text-to-image generation, image editing, embodied scene generation, embodied transfer, and embodied video generation. This unified framework preserves the generalization of the pre-trained world foundation model while adapting it to embodied settings. Xiaomi-Robotics-U0 is the first model to support high-quality multi-view scene generation across multiple robot embodiments and to introduce structured, controllable embodied transfer for fine-grained editing while preserving multi-view consistency and interaction dynamics. It achieves state-of-the-art results on single-step and sequential generation tasks, outperforming GPT-Image-2.0 in human evaluations of embodied scene generation and transfer, ranking first on World Arena for embodied video generation, and improving the out-of-distribution success rate of pi\_0.5 from 36.9% to 63.2% on challenging real-world manipulation tasks. These results show that foundation world models can serve both as embodied world models and scalable data engines for embodied intelligence. Code and checkpoints are available at https://robotics.xiaomi.com/xiaomi-robotics-u0.html.
