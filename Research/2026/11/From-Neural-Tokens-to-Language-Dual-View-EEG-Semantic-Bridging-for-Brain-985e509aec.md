---
title: "From Neural Tokens to Language: Dual-View EEG Semantic Bridging for Brain-to-Text Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24197"
tags: ["EEG-to-text", "语义桥接", "脑机接口"]
---

# From Neural Tokens to Language: Dual-View EEG Semantic Bridging for Brain-to-Text Generation

提出双视角EEG语义令牌桥接框架，用原图与草图监督学习EEG语义流并接入LLM，实现视觉诱发EEG到文本生成。

[阅读原文](https://arxiv.org/abs/2611.24197)

## 内容

arXiv:2611.24197v1 Announce Type: new
Abstract: Visually evoked EEG-to-text generation aims to produce natural-language descriptions from neural responses elicited by visual stimuli. Existing approaches typically compress EEG signals into a single global representation and directly project it into the hidden space of a large language model (LLM), which may limit the preservation of complementary visual semantics under noisy and subject-dependent EEG signals. We propose a dual-view semantic token bridging framework that exploits raw images and sketch images as complementary visual supervision to learn raw-oriented and sketch-oriented EEG semantic token streams. To interface these structured neural representations with an LLM, we introduce a branch-specific semantic query bridge that aggregates each token stream into compact semantic slots and converts them into LLM-compatible soft prompts. A progressive adaptation strategy further transitions the learned visual-semantic interface from image-supported training to image-free EEG-conditioned generation. Experiments demonstrate strong subject-wise EEG classification performance and competitive EEG-to-text generation across multiple LLM backbones. Ablation, branch-level representation, and EEG-label disentanglement analyses further show that the two EEG streams learn complementary view-oriented representations and that EEG-derived prompts provide sample-specific information beyond category labels.
