---
title: "Consomm\\'e: Conditioned Token Merging for Split Inference"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32794"
tags: ["Consommé", "Token合并", "拆分推理"]
---

# Consomm\'e: Conditioned Token Merging for Split Inference

提出Consommé用CLS信息瓶颈与学习式patch门控，在冻结骨干的拆分推理中压缩传输token。

[阅读原文](https://arxiv.org/abs/2610.32794)

## 内容

arXiv:2610.32794v2 Announce Type: replace
Abstract: Split inference partitions a Vision Transformer between a resource-constrained edge device and a server. However, transmitting intermediate tokens across the communication channel is costly. Deploying fine-tuned backbones to every endpoint becomes expensive as well. We study token reduction for split inference under a frozen backbone, where only a small adapter is shipped. We observe that the CLS token plays a dual role: it acts as the global summary the receiver needs for classification, and it serves as a signal on which patches to keep. We propose Consomm\'e, a method utilizing both characteristics. There, an information bottleneck compresses the CLS token into a compact latent which is transmitted in place of the full CLS token and conditions a learned patch gate merging patches into exactly $k$ tokens via soft assignment. It reaches any budget in a single step, thus escaping the per-layer cap of bipartite matching (BPM). On DeiT-S/T, it leads all methods at aggressive token budgets and remains operable at shallow splits where BPM cannot operate, while matching fine-tuned methods at gentle budgets at a fraction of their deployment cost.
