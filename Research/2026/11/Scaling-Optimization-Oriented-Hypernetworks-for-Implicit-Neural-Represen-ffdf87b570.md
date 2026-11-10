---
title: "Scaling Optimization-Oriented Hypernetworks for Implicit Neural Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10509"
tags: ["超网络", "隐式神经表示", "注意力"]
---

# Scaling Optimization-Oriented Hypernetworks for Implicit Neural Representations

用注意力替代MLP构建优化导向超网络，单次前向生成INR参数并扩展至更大目标网络宽度。

[阅读原文](https://arxiv.org/abs/2611.10509)

## 内容

arXiv:2611.10509v1 Announce Type: new
Abstract: We present a hypernetwork that generates the parameters of an implicit neural representation (INR) for a given signal in a single forward pass, without test-time optimization. Existing hypernetworks for this problem either ignore the chain-rule structure of the test-time optimization that produces an INR or, when they preserve it, instantiate the structure with MLPs whose parameter count grows quartically in target-network width. Our central contribution is to show that this parameter-count cost is structural to the MLP instantiation, not to the optimization-oriented principle of preserving chain-rule structure, and to resolve it by replacing the MLP body with attention. The resulting hypernetwork combines three design choices: an output-neuron-centric tokenization that aligns the token axis with each layer's output-neuron axis; an information-flow consistency rule that fixes the role of every cross-attention module from the representation its output should occupy; and a token-space iterative rollout that realizes the five quantities one optimization step on the target INR computes as five cross-attention modules with parameter count independent of target-network width. Across five 2D and 3D INR generation benchmarks, our method outperforms the state-of-the-art single-pass and optimization-oriented baselines; scales to target-network widths at which the MLP-based optimization-oriented paradigm exhausts GPU memory; and produces the highest result on NeRF generation without ground-truth INR weights supervision.
