---
title: "From Pre-Attentive Pop-Out to Diagnostic Meaning: How CNNs and Vision Transformers Use Color from Early to Deep Layers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03861"
tags: ["颜色表征", "ResNet vs ViT", "线性探针"]
---

# From Pre-Attentive Pop-Out to Diagnostic Meaning: How CNNs and Vision Transformers Use Color from Early to Deep Layers

用心理物理判据逐层探测ResNet-18与ViT-B/16的颜色可用性，ViT各层保持弹出效应而深层CNN丧失。

[阅读原文](https://arxiv.org/abs/2612.03861)

## 内容

arXiv:2612.03861v1 Announce Type: new
Abstract: Deep vision models are widely used where color carries critical information, yet it is unclear where in a network color remains usable, and whether this resembles human vision. We address this with a psychophysical criterion. In human vision, color is registered pre-attentively, so that a color singleton "pops out" however many distractors surround it, and it is later integrated with form and context to carry meaning. We train linear probes on frozen activations from every stage of ResNet-18 and every block of ViT-B/16 to detect a red target in synthetic search displays with 4 to 32 distractors, and summarize each layer by its set-size slope: the change in accuracy per doubling of set size. We apply the same probes to pseudo-colored ECG heartbeats, where color signals drug-induced QT-prolongation risk, with grayscale renderings as a control. Early layers of both networks meet the pop-out criterion, decoding the target at ceiling regardless of set size. Deep ResNet-18 stages lose this property (-10.6 percentage points per doubling at the final stage), whereas ViT-B/16 retains it at every block (absolute slope < 0.1 points). Re-coding the input in opponent-color space reduces the ResNet-18 cost to -0.4 points per doubling for homogeneous distractors and -3.9 points for heterogeneous ones. On the ECGs, color improves balanced accuracy over grayscale at every depth, and in ViT-B/16 diagnostic performance rises with depth (0.864 to 0.945). The results provide practical guidance on layer and input-encoding choices for color-critical applications, and a simple, human-grounded test for representations in vision models.
