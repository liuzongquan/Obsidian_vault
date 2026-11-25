---
title: "Adaptation Circuits for Compute-Efficient Fine-Tuning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.08336"
tags: ["CFT", "参数高效微调", "VTAB-1k"]
---

# Adaptation Circuits for Compute-Efficient Fine-Tuning

提出Circuit Fine-Tuning，按归因预选适配电路，平均24轮达最优且训练FLOPs为最高效基线的1/1.1-1/3.6。

[阅读原文](https://arxiv.org/abs/2608.08336)

## 内容

arXiv:2608.08336v2 Announce Type: replace
Abstract: Parameter-Efficient Fine-Tuning (PEFT) has become the de facto standard for adapting Vision Transformers (ViTs) to downstream tasks. While parameter count has been the dominant efficiency metric in PEFT, it does not imply compute efficiency: parameter-sparse methods can still incur full-model training cost per step, and typically need long schedules to reach peak accuracy. Across seven fine-tuning methods on ViT-B/16, trainable parameters span $0.1\%$ to $100\%$ of the backbone, while the measured time of a training epoch stays within $0.74\times$ to $1.69\times$ that of full fine-tuning and does not necessarily grow with the trainable fraction. We introduce Circuit Fine-Tuning (CFT), which uses attribution to select an adaptation circuit, a parameter-budgeted set of attention heads and MLP blocks, before any task head is trained, and tunes it in place, reducing the number of training steps rather than the cost of a step. CFT adds no parameters, uses no learning-rate warmup, and leaves the inference graph unchanged. On VTAB-1k, CFT is comparable with the most accurate baseline while reaching its best checkpoint after $24$ epochs on average, against $35$ to $72$ for the baselines; at equal accuracy the most efficient baseline needs $1.1$ to $3.6\times$ the training FLOPs of CFT and $1.6$ to $3.8\times$ its training time. In a $5$-epoch comparison under domain shift, on mammography lesions (CBIS-DDSM), CFT has the highest F1 on ViT-B/16 and Swin-v2-B and ties on DINOv2. A feasibility study applies CFT to a vision-language model (Gemma-3) as well.
