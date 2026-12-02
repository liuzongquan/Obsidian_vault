---
title: "Pace Motion Your Way: Decoupling Content and Timing in Motion Tokenization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01596"
tags: ["KATok", "运动分词", "文生动作"]
---

# Pace Motion Your Way: Decoupling Content and Timing in Motion Tokenization

提出运动分词器KATok，用弧长重参数化将动作内容与执行节奏解耦为两类token流，实现一致内容表示与可调节奏控制。

[阅读原文](https://arxiv.org/abs/2612.01596)

## 内容

arXiv:2612.01596v1 Announce Type: new
Abstract: Discrete motion tokenization has been widely adopted for text-to-motion generation, enabling compact representations for generative modeling. However, existing tokenization typically encodes motion at fixed temporal intervals, coupling motion content with execution speed. This leads to inconsistent token representations of the same movement across different execution speeds. To address this limitation, we propose the Kinematic Arc-Length Tokenizer (KATok), which decouples motion content and temporal pacing by arc-length reparametrization and encodes them into complementary token streams. Content tokens represent what movement is performed, while pacing tokens encode when each part occurs. This decomposition enables consistent content representations while making temporal pacing an explicit target for generation. We leverage this structure in a text-conditioned generator that first predicts content tokens, followed by pacing tokens conditioned on the generated content and text. By reconstructing motion from both streams, KATok enables flexible pacing control while preserving the underlying movement. On HumanML3D and Motion-X, our method achieves high-quality motion reconstruction and text-to-motion generation. Further analyses confirm the stability of content representations across different execution speeds, demonstrating the effectiveness of decoupling motion content from temporal pacing.
