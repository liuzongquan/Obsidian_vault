---
title: "Is an AI Agent a Medical Reader? A Controlled Human-Agent Annotation Study for Medical Image Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04626"
tags: ["医疗标注", "GPT-6.1 Sol", "分割一致性"]
---

# Is an AI Agent a Medical Reader? A Controlled Human-Agent Annotation Study for Medical Image Segmentation

开展8个智能体与4名专家的受控标注研究，最佳智能体Dice 0.669接近专家0.716，修正标签仅需人工0.63时间。

[阅读原文](https://arxiv.org/abs/2612.04626)

## 内容

arXiv:2612.04626v1 Announce Type: cross
Abstract: General-purpose AI agents can now operate interactive segmentation models: they inspect rendered views, place prompts, and refine the segmentation. Whether an agent can replace a human annotator remains unclear: agents have only been scored against reference masks, on a few dozen targets, without comparison to experts performing the same task. We present Yggdrasil, an open-source annotation platform that registers AI agents alongside human annotators, and use it for a controlled reader study: eight agents and 4 expert annotators segment the same scans with the same interactive model, guidelines, tools and instrumentation. The agents read 360 scans and 30 video clips, 947 targets in CT, cone-beam CT, MRI, and laparoscopic video. Four findings follow. (i) The best agent, GPT-6.1 Sol, comes closest to the human readers on the scans they annotated from scratch (0.669 vs. 0.716 Dice; its agreement with them is 89% of their agreement with each other), and on 4 of 12 structures it is as accurate as the readers and agrees with them as closely as they agree with each other. (ii) Agents differ mainly in finding structures: the first prompt an agent places lands on the target for 37-78% of targets, and on the targets every agent finds, the best three agents reach 0.87 Dice and the others 0.79-0.85. (iii) Agent confidence predicts segmentation accuracy (Spearman's $\rho$ between confidence and Dice up to 0.72); masks rated 4-5 of 5 are as accurate as the readers', and if humans redo only the remaining targets, the labels reach human accuracy with 30% less human time. (iv) Agent labels are useful: correcting them takes 0.63 of the time needed to annotate from scratch, and on easy and medium structures a network trained on them alone outperforms one trained on expert labels for a quarter of the scans. A mask costs 0.18 dollars. We release the platform at https://github.com/AImageLab-zip/yggdrasil4.
