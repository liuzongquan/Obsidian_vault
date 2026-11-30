---
title: "IR4RL: Reinforcement Learning from Intermediate Renders for Image-to-Code Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.34587"
tags: ["IR4RL", "图像转代码", "中间渲染奖励"]
---

# IR4RL: Reinforcement Learning from Intermediate Renders for Image-to-Code Generation

提出IR4RL，利用代码前缀可执行产生的中间渲染差异构造Token级过程奖励，在图像转SVG与TikZ任务上超过SFT与GRPO。

[阅读原文](https://arxiv.org/abs/2609.34587)

## 内容

arXiv:2609.34587v2 Announce Type: replace-cross
Abstract: Reinforcement learning is increasingly used to post-train vision-language models for image-to-code generation, such as generating SVG code from a reference image, by optimizing rewards computed from the final rendered output. However, relying on a single terminal reward provides sparse feedback that is poorly aligned with the contribution of individual tokens. A generated program may contain operations that accurately reproduce some parts of the target image alongside others that introduce errors, yet all tokens are trained from the same final outcome. We observe that many intermediate code prefixes are not only executable, but already produce meaningful partial renders that reflect progress toward the target. This property provides a natural source of denser supervision during generation. Based on this observation, we introduce IR4RL, an RL framework with a token-level render-progress reward that turns changes between intermediate renders into localized feedback for the generated sequence. We evaluate our approach on Image-to-SVG and Image-to-TikZ generation. Across both tasks, our method improves over supervised fine-tuning and standard GRPO, yielding new state-of-the-art open-source models. This shows that intermediate rendering provides a simple and effective source of process supervision for RL post-training of image-to-code models.
