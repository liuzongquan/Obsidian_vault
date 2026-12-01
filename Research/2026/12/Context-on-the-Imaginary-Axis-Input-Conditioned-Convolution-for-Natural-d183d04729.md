---
title: "Context on the Imaginary Axis: Input-Conditioned Convolution for Natural Language Inference"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39142"
tags: ["IC³", "自然语言推理", "复数卷积"]
---

# Context on the Imaginary Axis: Input-Conditioned Convolution for Natural Language Inference

提出输入条件复数卷积IC³，无需注意力，在ANLI、FOLIO、SNLI上平均准确率优于四个解码器架构。

[阅读原文](https://arxiv.org/abs/2611.39142)

## 内容

arXiv:2611.39142v1 Announce Type: new
Abstract: We propose Input-Conditioned Complex Convolution (IC$^{3}$), an attention-free method for natural language inference. Building on complex token representations whose imaginary part carries context, IC$^{3}$ generates both a value sequence and a convolution kernel from each premise--hypothesis pair. The kernel determines how the values are combined across the sequence, and the real part of the complex convolution is used to update the token representations. Zero-padded Fourier transforms compute this convolution exactly. Our analysis characterizes the resulting input-dependent operators, establishes limits on their approximation using fixed operators, and separates the effects of changes in the values and the kernel. To compare architectures without the effect of pretraining, we train all models from scratch on the same data with deterministic training and ten random seeds. IC$^{3}$ achieves higher mean accuracy than four decoder architectures with comparable parameter counts on ANLI, FOLIO, and SNLI with reduced training data. With the rest of the model unchanged, FNet-style, Orchid-based, and adaptive frequency filtering mixing reach lower mean accuracy than the IC$^{3}$ convolution on all three ANLI rounds. Interventions on the trained model show that prediction depends on input conditioning and on the imaginary part.
