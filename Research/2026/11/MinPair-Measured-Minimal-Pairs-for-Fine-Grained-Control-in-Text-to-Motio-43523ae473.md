---
title: "MinPair: Measured Minimal Pairs for Fine-Grained Control in Text-to-Motion Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32549"
tags: ["MinPair", "文本生成动作", "细粒度控制"]
---

# MinPair: Measured Minimal Pairs for Fine-Grained Control in Text-to-Motion Generation

MinPair用测量得到的最小对比对训练扩散去噪器，模板编辑跟随率从11%升至60%。

[阅读原文](https://arxiv.org/abs/2611.32549)

## 内容

arXiv:2611.32549v1 Announce Type: new
Abstract: Text-to-motion generation has made great progress in capturing what action to perform, yet it remains limited in controlling how that action is executed. For example, when only the height word of a kick request changes, none of the tested state-of-the-art methods reaches all three of knee, waist and head height. The other words of a caption usually imply an attribute such as height, so neither the training loss nor the standard metrics require a model to use the word that states it. A model has to use this word only when it alone separates two otherwise identical captions. We introduce MinPair, which creates such caption pairs from real motion clips. It starts from rule-based motion descriptors that measure the 3D body motion of each clip. From these descriptors a language model writes MinPair captions, timed body-part captions that say how each body part moves. The same descriptors show in which attributes two clips of the same action differ. A measured minimal pair joins the true caption of one clip with an altered copy in which only one attribute takes the value measured in the other clip. A contrastive pair loss then requires a diffusion denoiser to reconstruct the clip more accurately from its true caption than from the altered copy. Training needs no synthetic motion and inference stays unchanged. Control is tested on 22 target tasks and on caption edits that each change one attribute. MinPair captions alone help motions reach their targets and improve the standard metrics M2M, R@3 and FID, yet a model trained on them still ignores most single-word edits. The pair loss raises the share of followed template edits from 11% to 60%, while the standard metrics do not improve further. With body-part captions, MinPair reaches more targets than state-of-the-art methods that were trained on up to 99 times more motion data.
