---
title: "LesionSpeak: Segmentation-guided LoRA adaptation of a vision-language model for grounded brain MRI report generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36529"
tags: ["LesionSpeak", "脑MRI报告", "LoRA"]
---

# LesionSpeak: Segmentation-guided LoRA adaptation of a vision-language model for grounded brain MRI report generation

提出LesionSpeak，用病灶分割监督做LoRA适配，提升脑MRI报告生成的侧别一致性。

[阅读原文](https://arxiv.org/abs/2611.36529)

## 内容

arXiv:2611.36529v1 Announce Type: cross
Abstract: Brain MRI report generation requires more than fluent text. A useful model must identify the lesion, use the MRI sequence context appropriately, and describe findings that match the input image. However, vision-language models trained only on image-report pairs often produce plausible reports that still confuse lesion side, misidentify sequence type, or mention unsupported findings. We present LesionSpeak, a segmentation-guided LoRA adaptation framework that uses lesion masks as training-time supervision without requiring masks at inference. Using 1,938 training MRI-report records from the AutoRG-Brain RadGenome-Brain MRI dataset, we encode segmentation-derived laterality and lesion attributes as structured training supervision and study contour-guided training. In the auxiliary comparison, all compared models receive MRI montages and sequence metadata; the auxiliary lesion-aware vision-adapted variant additionally predicts lesion attributes before generating a report. On 580 test records, without segmentation masks for input construction or generation, the fine-tuned baseline with seed 42 achieves BLEU-1 of 27.80, while the auxiliary variant achieves BLEU-1 of 30.89 +/- 1.16, BLEU-4 of 10.46 +/- 0.74, ROUGE-L of 34.00 +/- 0.95, and BERTScore-F1 of 57.27 +/- 0.59 across three training seeds (mean +/- sample standard deviation). Reference-text laterality agreement is 70.48 +/- 2.59% across three training seeds on 402 eligible test records, compared with 56.22% for the fine-tuned baseline (seed 42). Replacing the patient MRI with another patient's image from the same cohort and MRI sequence reduces laterality agreement by 16.92-24.13 percentage points across the three auxiliary-model seeds, whereas the fine-tuned baseline (seed 42) shows a 0.00-point difference, supporting image dependence of the auxiliary model's reference-text laterality agreement.
