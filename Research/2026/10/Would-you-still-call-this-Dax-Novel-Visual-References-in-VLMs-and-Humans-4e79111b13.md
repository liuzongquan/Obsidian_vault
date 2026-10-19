---
title: "Would you still call this Dax? Novel Visual References in VLMs and Humans"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.05409"
tags: ["NVRD", "视觉概念学习", "VLM泛化"]
---

# Would you still call this Dax? Novel Visual References in VLMs and Humans

发布19176张图、90个新概念的视觉指称数据集NVRD，发现模型在概念与先验知识冲突时难以在上下文中学到，且明显过度泛化。

[阅读原文](https://arxiv.org/abs/2606.05409)

## 内容

arXiv:2606.05409v4 Announce Type: replace-cross
Abstract: Vision-language models (VLMs), like human learners, are frequently exposed to new visual concepts, but how they map novel visual references to language after exposure remains largely underexplored, particularly when those references contradict prior knowledge from pre-training. To study this, we present the Novel Visual References Dataset (NVRD): 19,176 images spanning 90 visual concepts across different levels of visual novelty, each with up to 20 increasingly perturbed versions of the original object to probe generalization. Unlike prior work on visual augmentations of familiar concepts, NVRD comprises entirely novel, open-ended stimuli constructed from scratch, mirroring how humans encounter genuinely new concepts. We evaluate 3 open- and 2 closed-source models alongside 2,400 human judgments for direct human-model comparison, and find that (i) models struggle to acquire novel concepts in-context when they contradict prior knowledge, and (ii) while models and humans show correlated sensitivity to visual perturbations, models significantly overgeneralize, extending learned labels to stimuli that humans reject. We contribute NVRD as a corpus and benchmark for research on visual concept learning in both humans and machines.
