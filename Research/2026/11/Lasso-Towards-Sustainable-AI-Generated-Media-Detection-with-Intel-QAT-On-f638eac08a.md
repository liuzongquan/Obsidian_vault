---
title: "Lasso: Towards Sustainable AI-Generated Media Detection with Intel QAT On-Chip Compression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18895"
tags: ["Lasso", "AI生成内容检测", "Intel QAT"]
---

# Lasso: Towards Sustainable AI-Generated Media Detection with Intel QAT On-Chip Compression

逆向Intel QAT加速器构建AI生成内容检测器，文本检测197微秒且单次能耗降99%以上。

[阅读原文](https://arxiv.org/abs/2611.18895)

## 内容

arXiv:2611.18895v2 Announce Type: replace-cross
Abstract: Synthetic text, images, and video are rising. Software-only detectors are power-hungry, too slow, and costly, and do not scale with demand. When software cannot scale, historically hardware often comes to the rescue. We perform the first reverse engineering of a compression accelerator, the Intel QuickAssist Technology (QAT), and find that its latency depends on how its input repeats, not on what the bytes are, a property we call repetition-structure dependence. Using this information, we then build Lasso, a low-cost, high-performance detector for AI-generated content that turns the accelerator into a measuring instrument.
For text detection, Lasso achieves 100% accuracy on original DetectRL text and retains 92% average accuracy after paraphrasing, compared with 78% for Binoculars and 55% for DetectGPT. Across original, paraphrased, and lightly perturbed text, where perturbation inserts typos and substitutes words, it achieves 82% average accuracy, outperforming all five baselines. With topic, length, and formatting matched, accuracy reaches 95% for instruction-tuned generators, including when the tested generator is unseen. On the RAID benchmark of 11 text generators and eight writing domains, accuracy averages 82% when trained on one generator and tested on another, and 74% across eight held-out domains. Detection takes 197 $\mu$s, at least 356$\times$ faster than each of the five baselines. At the same time, Lasso consumes over 99% less energy per check than both Binoculars and DetectGPT.
Beyond text, Lasso detects AI-generated videos, software code, and images with 78%, 70% and 98% accuracy, respectively, with low latency and power opening avenues for practical real time and edge device detection of multimodality AI artifacts for the first time. No other compared technique supports detection across all four modalities: text, video, images, and code.
