---
title: "Depth-Linked Residual Tokens for Multimodal Retrieval and Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26752"
tags: ["DepThink", "残差Token", "多模态检索"]
---

# Depth-Linked Residual Tokens for Multimodal Retrieval and Generation

提出深度关联残差Token框架，单次前向即可迭代式增强表示，训练加速至11.9倍、推理加速4.3倍。

[阅读原文](https://arxiv.org/abs/2611.26752)

## 内容

arXiv:2611.26752v1 Announce Type: cross
Abstract: Iterative architectures such as looped language models improve parameter efficiency and reasoning capacity of transformers, yet their sequential backbone iterations introduce substantial computational latency. Conversely, parallelizable learnable special tokens (such as the register tokens in Vision Transformer) enable efficient single-pass inference, but often suffer from the absence of sequential refinement and exhibit redundant representations across tokens. To address these challenges, we introduce Depth-Linked Residual Tokens (DepThink), an efficient framework designed for multimodal retrieval and generation. Operating within a single pre-filling forward pass, DepThink appends a sequence of K learnable residual tokens whose hidden states are coupled through a lightweight, learnable residual recurrence. This mechanism enables each residual token to progressively capture complementary information missed by preceding tokens. Theoretically, we prove that DepThink provides strictly expanded geometric directional reachability over standard learnable tokens and guarantees a provable one-step descent advantage. We evaluate DepThink across multimodal retrieval and generation tasks. DepThink consistently outperforms learnable-token baselines and matches or exceeds looped architectures across dense (2B, 8B) and sparse mixture-of-experts (30B-A3B) backbones under both LoRA and full-parameter fine-tuning, while accelerating training by up to 11.9 and inference by 4.3 over looped architectures.
