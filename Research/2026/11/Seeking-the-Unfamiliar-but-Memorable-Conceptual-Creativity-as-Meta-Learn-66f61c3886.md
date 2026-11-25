---
title: "Seeking the Unfamiliar but Memorable: Conceptual Creativity as Meta-Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.16477"
tags: ["概念创造力", "元学习", "扩散模型"]
---

# Seeking the Unfamiliar but Memorable: Conceptual Creativity as Meta-Learning

将概念创造力建模为Creator-Appraiser元学习配对，冻结扩散模型即可生成风格变体与新概念组合。

[阅读原文](https://arxiv.org/abs/2605.16477)

## 内容

arXiv:2605.16477v2 Announce Type: replace-cross
Abstract: What does it mean to create a new concept, rather than retrieve a familiar one? Repeatedly sampling a generative model at the same prompt produces variations with similar styles and typical content. We propose that creativity is the production of stimuli that are unfamiliar to an adaptive observer at first sight, but quickly learnable from a few exposures. We formalize this as a Creator-Appraiser pair: a Creator generates a candidate, an Appraiser adapts to it for a few inner-loop learning steps, and the Appraiser's improvement becomes the reward the Creator optimizes through. We instantiate the framework with diffusion as the Creator, an autoencoder Appraiser on MNIST, and a CLIP Appraiser with a low-rank adapter for natural images. With a frozen diffusion model and no additional language conditioning, the meta-learning gradient is enough to produce both stylistic variations and concept compositions beyond what the base model can generate on its own.
