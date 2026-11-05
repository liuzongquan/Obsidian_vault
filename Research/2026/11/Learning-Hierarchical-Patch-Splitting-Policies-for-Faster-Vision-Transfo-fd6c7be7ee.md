---
title: "Learning Hierarchical Patch Splitting Policies for Faster Vision Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05742"
tags: ["SPLIT", "自适应分块", "ViT加速"]
---

# Learning Hierarchical Patch Splitting Policies for Faster Vision Transformers

提出SPLIT，按模型语义学习分块策略，ViT分类精度不变而token数减少30%。

[阅读原文](https://arxiv.org/abs/2611.05742)

## 内容

arXiv:2611.05742v1 Announce Type: cross
Abstract: Vision Transformers (ViTs) are bottlenecked by the length of their input token sequence. Standard patchification fixes this length with a single patch size applied across the image, regardless of regional content. Prior work on adaptive patch sizing reduces token count by assigning coarser patches to visually simple regions, but relies on noisy pixel-level heuristics such as local entropy to make patchification decisions. We argue that this compute allocation should be grounded in the model's interpretation of task relevant information, not in raw pixel statistics. We introduce Split Policy Learned Image Tokenization which learns to allocate token resolution based on what the model finds meaningful, producing shorter token sequences that are better matched to task-relevant content. SPLIT matches the accuracy of full-resolution ViT classification baselines while using 30% fewer tokens. The same gains hold on dense prediction: SPLIT achieves competitive accuracy on COCO and ADE20K, demonstrating that semantically aligned patchification generalises well beyond classification.
