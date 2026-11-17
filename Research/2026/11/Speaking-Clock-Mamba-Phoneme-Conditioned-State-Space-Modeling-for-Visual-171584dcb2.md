---
title: "Speaking-Clock Mamba: Phoneme-Conditioned State-Space Modeling for Visual Forced Alignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18667"
tags: ["Speaking-Clock Mamba", "视觉强制对齐", "状态空间模型"]
---

# Speaking-Clock Mamba: Phoneme-Conditioned State-Space Modeling for Visual Forced Alignment

提出Speaking-Clock Mamba，将音素进度注入Mamba选择性扫描以做视觉强制对齐，LRS2/LRS3上稳定提升。

[阅读原文](https://arxiv.org/abs/2611.18667)

## 内容

arXiv:2611.18667v1 Announce Type: cross
Abstract: Visual forced alignment (VFA) locates phoneme and word boundaries in a silent talking-face video given its transcript. Existing methods mainly enforce transcript order at the decoding stage, leaving the encoder without an explicit mechanism to anchor its temporally evolving representation to transcript progress. As a result, phoneme-specific evidence is blurred and alignment drift accumulates over long sequences. In this paper, we propose Speaking-Clock Mamba, which makes transcript progress part of the temporal recurrence. A selective state-space (Mamba) backbone is inserted between the visual frontend and the Conformer cross-attention encoder, and a Phoneme-Conditioned Selective Scan (PCSS) conditions its input-dependent step size on a supervised, structurally monotone speaking clock that estimates progress through the transcript. Since causal and bidirectional variants of this backbone make complementary errors, a training-free selector picks the more confident alignment per utterance. Experiments on LRS2 and LRS3 show consistent gains over protocol-matched baselines, and the supervised clock provides an explicit estimate of alignment progress.
