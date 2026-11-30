---
title: "Believing Is Seeing: How Vision-Language Models Decide to Believe an Image"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36891"
tags: ["视觉语言模型", "先验覆盖", "注意力头"]
---

# Believing Is Seeing: How Vision-Language Models Decide to Believe an Image

跨11个视觉语言模型发现图像与先验冲突时共用同一注意力通路，先验覆盖源于常规读图路径。

[阅读原文](https://arxiv.org/abs/2611.36891)

## 内容

arXiv:2611.36891v1 Announce Type: cross
Abstract: When responding to a prompt, vision-language models must integrate both text and visual information, along with their priors. When the image contradicts what a model expects to see, the model often decides to answer based on its prior, rather than an answer grounded in the image. We explore how this decision is made in eleven open models across eight different architectures. We measure how strongly the model prefers an image-based answer over a prior-based one, and we intervene on this preference at multiple stages from the input pixels to the output. We find that the decision weighs two independent cues, how clear the image is and how strong the prior is, and that blurring the image lowers a model's image reliance whether the prior is weak or strong. Within the image, the aspect that matters most is the object that contradicts the prior. Degrading the contradicting object can change the decision, degrading an equal area elsewhere does not, and restoring the object alone on a blurred image raises a model's image reliance. Inside the model, we show that the object's evidence moves from the image tokens to the answer position at a characteristic depth, in the second half of the network, where a small set of attention heads write it into the answer. The model uses this pathway whether or not the image conflicts with its prior. Removing the heads hands decisions to the prior, but amplifying them wins back only 12 to 33% of the overridden images, and no edit of a clean input image that we tried raises the image's win rate. Prior override therefore arises on the model's ordinary pathway for reading images, and our results point to that pathway, not the input image, as the place where a correction must act.
