---
title: "Revisiting Rotary Frequencies for Multi-View Attention"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00223"
tags: ["旋转位置编码", "多视角注意力", "新视角合成"]
---

# Revisiting Rotary Frequencies for Multi-View Attention

分析多视角注意力的旋转位置编码频率，混合粗细频率更好编码连续跨视角位置，提升新视角合成与深度估计。

[阅读原文](https://arxiv.org/abs/2612.00223)

## 内容

arXiv:2612.00223v1 Announce Type: new
Abstract: Incorporating camera geometry into multi-view attention makes spatial relationships between image patches explicit. Recent projection-based positional encodings use camera geometry and depth hypotheses to project patch positions from one view into another, then encode their positions with rotary positional encoding (RoPE). However, the rotary frequency settings used by these encodings are largely inherited from standard 2D image RoPE. On a regular 2D patch grid, relative offsets are integer multiples of the patch spacing, whereas cross-view projections generally fall between patch centers. We investigate whether frequency choices suited to the patch grid remain appropriate for these continuous positions. Our analysis shows that frequencies producing identical rotary patterns on the grid can behave differently between patch centers. Guided by this distinction, we combine coarse and fine rotary frequencies to better encode continuous cross-view positions, without changing the model architecture. Controlled experiments link the performance gain to geometrically meaningful continuous projections, and test-time interventions show that the fine-frequency rotations mainly affect the features transferred between views. The configuration improves novel view synthesis and transformer-based depth estimation, while its benefits vary across datasets and architectures. These findings suggest that rotary frequency selection is a simple and practical design choice for multi-view attention.
