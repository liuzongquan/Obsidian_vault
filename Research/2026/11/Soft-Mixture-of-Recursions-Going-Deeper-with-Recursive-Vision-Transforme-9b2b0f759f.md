---
title: "Soft Mixture-of-Recursions: Going Deeper with Recursive Vision Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.00774"
tags: ["SoftMoR", "递归ViT", "参数高效"]
---

# Soft Mixture-of-Recursions: Going Deeper with Recursive Vision Transformers

提出SoftMoR按token学习组合递归步骤表示，递归深度从1增至3使ImageNet top-1从79.83%升至82.45%。

[阅读原文](https://arxiv.org/abs/2607.00774)

## 内容

arXiv:2607.00774v2 Announce Type: replace
Abstract: Vision Transformers are typically scaled by increasing depth or width, at the cost of more unique parameters. We explore recursion as an alternative scaling axis that increases effective computational depth through parameter reuse. Yet simply increasing recursion depth does not reliably improve performance because representations from different recursion stages are not fully utilized. We propose Soft Mixture-of-Recursions (SoftMoR), which learns token-wise weights to combine representations across recursion steps, and instantiate it as the Soft Recursive Vision Transformer (SR-ViT). Experiments on ImageNet-1K, COCO, and ADE20K show that SR-ViT can benefit from deeper recursion while adding few parameters. On ImageNet-1K, increasing recursion depth from T=1 to T=3 improves top-1 accuracy from 79.83% to 82.45% with only 1.1M additional parameters. At matched effective depth, SR-ViT also outperforms independently parameterized counterparts with substantially fewer parameters. These results support recursive deepening as an effective, parameter-efficient scaling axis for Vision Transformers. The code is available at https://github.com/sangin-lee/sr-vit .
