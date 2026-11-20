---
title: "MoGloss: Joint Motion and Pseudo-Gloss Pretraining for American Sign Language Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25333"
tags: ["MoGloss", "伪gloss预训练", "手语翻译"]
---

# MoGloss: Joint Motion and Pseudo-Gloss Pretraining for American Sign Language Understanding

两阶段运动重构加伪gloss联合预训练，在How2Sign等美国手语翻译数据集上超过Uni-Sign与SHuBERT。

[阅读原文](https://arxiv.org/abs/2611.25333)

## 内容

arXiv:2611.25333v1 Announce Type: new
Abstract: Sign language translation and recognition have been shown to benefit from various pretraining approaches. We propose a novel two-stage pretraining approach for the motion encoder, which first learns to reconstruct masked motion, followed by joint masked prediction of pseudo-gloss units and motion. Pseudo-glosses serve as an intermediate structured representation of natural language text and are obtained from the captions by a large language model. We curate a corpus of about 1,100 hours of American Sign Language from five public datasets, estimate 2D pose for all clips and define an evaluation protocol. We then reproduce state-of-the-art translation methods and evaluate them using the same train and test splits. We propose a translation model built on our pretraining strategy, and this model outperforms the previous state-of-the-art methods Uni-Sign and SHuBERT, as well as the YouTube-ASL baseline, on the How2Sign, ASL STEM Wiki and OpenASL datasets. Furthermore, the gain from the joint pretraining using motion and pseudo-gloss grows as translation data shrinks. A classifier built on the same encoder also achieves state-of-the-art accuracy on ASL Citizen isolated sign recognition and outperforms our reproduction of Uni-Sign on WLASL2000.
