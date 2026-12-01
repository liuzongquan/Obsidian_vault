---
title: "PreFLOP: Fast, Faithful Image and Video Previews via Spectral Downsampling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39880"
tags: ["PreFLOP", "生成预览", "谱下采样"]
---

# PreFLOP: Fast, Faithful Image and Video Previews via Spectral Downsampling

提出免训练PreFLOP对中间潜变量谱下采样并低分辨率补全，为图像视频生成提供高保真预览并降低评估成本。

[阅读原文](https://arxiv.org/abs/2611.39880)

## 内容

arXiv:2611.39880v1 Announce Type: new
Abstract: Creating an image or video often means discovering, through successive iterations, how to express what one wants, and what one wants in the first place. Users revise the prompt, seed, or settings in response to what they see, but each revision requires another full generation to evaluate, making visual feedback expensive and the process slow. Our goal is to provide this feedback through a preview: an image or video that closely resembles the full output at a fraction of the generation cost. We present PreFLOP (Predictive Flow Previews), a training-free method that spectrally downsamples a full-resolution intermediate latent and completes the preview at lower resolution. It retains the low-frequency DCT coefficients and realigns the downsampled latent's noise level, while a schedule search determines when to downsample and how to allocate the remaining steps across lower resolutions. Experiments on FLUX.1-dev, SD3.5-Large, and Wan2.1 show that PreFLOP achieves higher fidelity to the full output than any tested baseline, a result supported by a human evaluation. Seed rankings computed on previews better match those on full outputs, under seven image scorers and six video measures. Fine-tuning a low-resolution LoRA further improves performance. Finally, we formulate spectral consistency, a key property for generation across resolutions, as three commutation conditions that can serve as training objectives.
