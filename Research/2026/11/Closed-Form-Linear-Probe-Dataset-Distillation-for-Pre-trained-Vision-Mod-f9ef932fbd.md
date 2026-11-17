---
title: "Closed-Form Linear-Probe Dataset Distillation for Pre-trained Vision Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 67
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07194"
tags: ["CLP-DD", "数据集蒸馏", "线性探测"]
---

# Closed-Form Linear-Probe Dataset Distillation for Pre-trained Vision Models

提出闭式线性探测数据集蒸馏CLP-DD，用样本空间核岭求解诱导分类器，ImageNet-1K上约快14倍且内存更省。

[阅读原文](https://arxiv.org/abs/2605.07194)

## 内容

arXiv:2605.07194v2 Announce Type: replace
Abstract: Dataset distillation compresses a large training set into a small synthetic set that preserves downstream training utility. While most existing methods target training networks from scratch, modern visual transfer learning often uses frozen pre-trained encoders followed by lightweight linear probing. Existing distillation methods for this setting either unroll iterative linear-probe updates with trajectory-based gradient matching, or rely on closed-form formulations originally designed for from-scratch training with neural-tangent-kernel (NTK) approximations. Neither route exploits the fact that frozen-feature linear probing admits a closed-form solution determined directly by the pre-trained features themselves, with no infinite-width approximation and no inner-loop trajectory. We propose Closed-Form Linear-Probe Dataset Distillation (CLP-DD), a bilevel formulation that computes the linear probe induced by the synthetic set with a sample-space kernel ridge solver. The synthetic images are then updated by evaluating this induced classifier on real features through a temperature-scaled softmax cross-entropy, where the classifier columns act as learned class anchors in feature space. We further show that the choice of outer objective is decisive: pairing the closed-form inner solver with a standard MSE outer loss substantially underperforms trajectory-based methods, while the discriminative outer loss closes most of the gap. On ImageNet-100 with four pre-trained backbones, CLP-DD substantially improves over LGM without DSA and approaches LGM with DSA at a fraction of the computational cost. On ImageNet-1K, CLP-DD matches or surpasses LGM with DSA on three of four backbones while running roughly $14\times$ faster and using less than one-eighth of the GPU memory. The code is available at https://github.com/Guang000/CLP-DD.
