---
title: "Towards Practical Algorithm Selection for Unsupervised Domain Adaptation in Medical Imaging"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.28125"
tags: ["无监督域适应", "算法选择", "医学影像"]
---

# Towards Practical Algorithm Selection for Unsupervised Domain Adaptation in Medical Imaging

提出无标签两级一致性选择准则，为医学影像UDA自动选算法与超参。

[阅读原文](https://arxiv.org/abs/2607.28125)

## 内容

arXiv:2607.28125v4 Announce Type: replace-cross
Abstract: Numerous unsupervised domain adaptation (UDA) algorithms exist, but for clinical practice, selecting the best-suited one along with proper hyperparameters often remains unclear, as the unlabeled deployment (target) domain prevents direct evaluation. We propose a label-free criterion that jointly selects the algorithm and hyperparameters for UDA. Given a pool of candidate models from multiple algorithms trained with different hyperparameters, our approach scores each candidate against an agreement reference, and selects the one with the highest score. The agreement reference is constructed in two levels without using target labels. First, we leverage multiple label-free selection signals, using each to nominate a model within every algorithm. Second, the nominated models are aggregated across algorithms to form a reference prediction for each unlabeled target sample. The candidate whose predictions agree most with this reference is then selected for deployment. Experimental results on four brain MRI and four chest X-ray datasets across seven clinically relevant transfer scenarios show that our method achieves better selection performance than individual validators and remains effective across different algorithm pools. Our approach takes a step towards practical, label-free algorithm selection for clinical deployment of UDA. Our code is open sourced at https://github.com/xiongyiheng/Complete-Unsupervised-Domain-Adaptation-Pipeline/tree/main/two-level-algorithm-selection.
