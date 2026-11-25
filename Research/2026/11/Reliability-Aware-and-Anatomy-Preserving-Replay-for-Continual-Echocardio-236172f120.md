---
title: "Reliability-Aware and Anatomy-Preserving Replay for Continual Echocardiographic Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31270"
tags: ["RAR-Net", "持续学习", "超声分割"]
---

# Reliability-Aware and Anatomy-Preserving Replay for Continual Echocardiographic Segmentation

提出RAR-Net可靠性感知回放框架，缓解持续超声心动图分割中的灾难遗忘。

[阅读原文](https://arxiv.org/abs/2611.31270)

## 内容

arXiv:2611.31270v1 Announce Type: cross
Abstract: Continual echocardiographic segmentation remains challenging due to catastrophic forgetting, domain shifts, and heterogeneous anatomical supervision. Existing continual-learning methods often struggle to preserve previously acquired knowledge while adapting to new imaging distributions, particularly under limited replay memory and incomplete anatomical annotations. To address these challenges, we propose the Reliability-Aware Replay Network (RAR-Net), a continual segmentation framework integrating multi-factor exemplar prioritization, protected task-aware memory, forgetting-conditioned adaptive replay, and structure-aware supervision. RAR-Net combines class, boundary, image, anatomical, and temporal reliability criteria to prioritize informative historical examples, while adaptive replay regulates their contribution during sequential training. Structure-aware supervision further reinforces previously learned anatomical knowledge when subsequent datasets provide incomplete annotations. Extensive experiments performed on CAMUS, CardiacNet, and EchoNet-Dynamic demonstrate that our RAR-Net achieves the highest final average accuracy among the evaluated continual-learning methods, with competitive historical knowledge retention and segmentation performance approaching the offline joint-training reference. These findings indicate that coordinating reliability-guided memory management, forgetting-conditioned replay, and anatomy-specific supervision can support knowledge retention and adaptation under the evaluated sequence of heterogeneous echocardiographic datasets.
