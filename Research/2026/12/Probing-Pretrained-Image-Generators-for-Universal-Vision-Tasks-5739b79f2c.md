---
title: "Probing Pretrained Image Generators for Universal Vision Tasks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04585"
tags: ["生成器探针", "通用视觉基准", "少样本演示"]
---

# Probing Pretrained Image Generators for Universal Vision Tasks

冻结预训练图像生成器权重仅调制层特征，16对示例即让六个生成器在13项视觉任务上从20%升至55%。

[阅读原文](https://arxiv.org/abs/2612.04585)

## 内容

arXiv:2612.04585v1 Announce Type: new
Abstract: Modern image generators are trained to follow text instructions, yet text alone struggles on vision tasks that demand exact pixel layouts and output formats. We hypothesize that such large-scale pretraining already gives these models broad visual knowledge, and that all we need is a better method to bring it out. In this research, we find that a good probing method can be as simple as modulating layer feature outputs while keeping all pretrained weights frozen. With guidance from even a single visual demonstration pair at test time, pretrained generators can be steered toward the desired output distribution. We create Generalist Vision Bench, collecting thirteen established vision tasks scored from 0\% (copying the input) to 100\% (ground truth). Our experiments show that with only 16 randomly chosen demonstration pairs, the average performance of six pretrained generators rises from 20\% to 55\% on validation and from 23\% to 57\% on test (17,511 queries). This simple probe also reveals interesting properties, including shared task structure and the ability to predict heavy fine-tuning rankings. Its potential is further validated on additional official vision benchmarks and more challenging tasks within and beyond vision tasks.
