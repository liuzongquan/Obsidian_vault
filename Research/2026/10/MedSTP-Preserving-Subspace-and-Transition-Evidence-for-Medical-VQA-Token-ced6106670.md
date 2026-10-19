---
title: "MedSTP: Preserving Subspace and Transition Evidence for Medical VQA Token Pruning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22751"
tags: ["MedSTP", "医学VQA", "视觉token剪枝"]
---

# MedSTP: Preserving Subspace and Transition Evidence for Medical VQA Token Pruning

提出免训练的子空间-转移视觉token剪枝MedSTP，用主成分支持度与网格转移先验保留边界纹理证据，在RadImageNet-VQA等基准表现稳定。

[阅读原文](https://arxiv.org/abs/2610.22751)

## 内容

arXiv:2610.22751v1 Announce Type: new
Abstract: Medical vision-language models (VLMs) for visual question answering (VQA) often pass long visual-token sequences to the language model, making visual-token pruning attractive but risky for medical images, where answers may depend on localized boundary and texture evidence. We study training free pre-decoding pruning and treat pruning as a subspace stable evidence preservation problem. The retained tokens should remain close to the dominant visual evidence subspace induced by the full token set. To this end, we propose \emph{Subspace-Transition Token Pruning} (\method{}), which estimates each token's spectral support from principal component space and constructs a compact representation subspace. To better reflect medical image structure, \method{} further uses a bounded token-grid transition prior to promote boundary and texture sensitive tokens. We evaluate \method{} on the closed-ended SLAKE and OmniMedVQA benchmarks and on RadImageNet-VQA, which provides both closed-ended and open-ended evaluations, using Lingshu-7B and Qwen3-VL-8B backbones. \method{} delivers consistently strong performance on both the closed-ended and open-ended RadImageNet-VQA evaluations. These results show that \method{} is an effective training free pruning framework for medical domain VQA.
