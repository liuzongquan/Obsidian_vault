---
title: "How Many Demonstrations Does a VLA Need? On the Sample Efficiency of VLA Finetuning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09964"
tags: ["VLA微调", "样本效率", "LIBERO"]
---

# How Many Demonstrations Does a VLA Need? On the Sample Efficiency of VLA Finetuning

研究六个VLA模型在四个LIBERO套件上的适配效率，发现全数据微调准确率相近的模型在50条演示下成功率可差3倍，π0.5样本效率最高。

[阅读原文](https://arxiv.org/abs/2611.09964)

## 内容

arXiv:2611.09964v1 Announce Type: new
Abstract: Pretrained vision language action (VLA) models show strong zero-shot performance, but are rarely deployed directly and are often first post-trained on demonstrations from the target setting. Yet VLAs are typically compared by zero-shot or full-data fine-tuned success, revealing little about the data and compute required for adaptation. We study adaptation efficiency for six VLAs ($\pi\_{0}$, $\pi\_{0.5}$, and GR00T N1-N1.7) on four LIBERO suites, varying both demonstrations and training steps. This reveals differences hidden by full-data fine-tuning: models within two points on the full LIBERO-Spatial dataset differ by up to $3\times$ in success with 50 demonstrations. $\pi\_{0.5}$ needs $2$--$5\times$ fewer demonstrations than $\pi\_{0}$ and is the most sample-efficient model at every budget, with the largest gap on the long-horizon suite. Within GR00T, N1.5 adapts more efficiently than N1.6 and N1.7 on three of four suites, despite their stronger zero-shot performance. We study one pretraining factor behind these differences by freezing the VLM during finetuning: this severely degrades the $\pi$ models, whose VLM is jointly trained with the action expert during pretraining, but barely affects GR00T models. Finally, validation loss on held-out demonstrations tracks closed-loop success within a suite, but understates how much more sample-efficient $\pi\_{0.5}$ is than $\pi\_{0}$.
