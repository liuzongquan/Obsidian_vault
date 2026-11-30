---
title: "Let Expert Confidence Guide LoRA Merging: Margin-Aware Spectral Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37767"
tags: ["MASAR", "LoRA合并", "谱适配"]
---

# Let Expert Confidence Guide LoRA Merging: Margin-Aware Spectral Adaptation

提出按专家置信度（分数间隔）自适应调整谱展平的免标签LoRA合并方法MASAR，CLIP ViT-B/32上超基线7个点。

[阅读原文](https://arxiv.org/abs/2611.37767)

## 内容

arXiv:2611.37767v1 Announce Type: cross
Abstract: Model merging combines LoRA experts specialized in different tasks into a single model without retraining, at the cost of interference between them. Recent methods reduce this interference by flattening the spectrum of each LoRA's weights, which can also weaken what each expert has learned. We show that flattening should adapt to the confidence of the experts. Less confident experts merge best when fully flattened, while more confident experts benefit from keeping more of their spectrum. We introduce MASAR, which measures this confidence with the margin, defined as the difference between an expert's top two class scores. Our method needs only one unlabeled example per task to compute this margin and set the amount of flattening. Since one example covers few input directions, we complement it with those encoded in the LoRA weights. This yields a closed-form merge that needs no labels, no training and no hyperparameter search. MASAR thus adapts to experts trained with different levels of confidence, where uniform flattening does not. On CLIP ViT-B/32, MASAR outperforms the best label-free baseline by more than 7 accuracy points. It even surpasses merges tuned on labeled data and gives the best label-free average on both ViT-L/14 and language tasks with Llama-3-8B. Our code is available at https://github.com/Harvard-AI-and-Robotics-Lab/masar-merging
