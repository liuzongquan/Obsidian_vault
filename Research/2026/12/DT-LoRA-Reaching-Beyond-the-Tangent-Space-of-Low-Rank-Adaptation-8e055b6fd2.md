---
title: "DT-LoRA: Reaching Beyond the Tangent Space of Low-Rank Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.17730"
tags: ["DT-LoRA", "LoRA", "切线空间"]
---

# DT-LoRA: Reaching Beyond the Tangent Space of Low-Rank Adaptation

分析LoRA梯度残差占主导且谱集中，提出将秩预算分为稳定与动态分支并用免矩阵随机SVD恢复主残差方向，无额外参数与推理成本。

[阅读原文](https://arxiv.org/abs/2610.17730)

## 内容

arXiv:2610.17730v2 Announce Type: replace
Abstract: Low-rank adaptation (LoRA) often underperforms full fine-tuning. We investigate this gap through a tangent-space lens: factorized updates are confined to the tangent space of the current low-rank factors, leaving gradient components outside this space unexploited. An analysis of ten representative LoRA variants reveals that these residual components dominate the gradient energy and exhibit strong spectral concentration. Motivated by this finding, we propose Dynamic Tangent LoRA (DT-LoRA), which partitions a fixed rank budget into stable and dynamic branches to capture the principal residual gradient directions. We show that these directions define the optimal update of a local quadratic model under orthogonal-complement and rank constraints. Matrix-free randomized SVD recovers them without materializing the residual gradient, while controlled write-back preserves accumulated updates and stabilizes training within the allocated rank. DT-LoRA adds no trainable parameters or inference cost over LoRA. Experiments across computer vision and natural language processing tasks show consistent performance gains, demonstrating the effectiveness of DT-LoRA. Moreover, despite being a general-purpose adaptation method, DT-LoRA outperforms task-specific approaches to open-vocabulary domain generalization for semantic segmentation, achieving state-of-the-art results. Code is available at https://github.com/Snipine/DT-LoRA.
