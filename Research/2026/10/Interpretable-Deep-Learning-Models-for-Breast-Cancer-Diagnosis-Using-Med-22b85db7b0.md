---
title: "Interpretable Deep Learning Models for Breast Cancer Diagnosis Using Medical Imaging"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37026"
tags: ["乳腺癌诊断", "DenseNet121", "Grad-CAM"]
---

# Interpretable Deep Learning Models for Breast Cancer Diagnosis Using Medical Imaging

在BreakHis上基准十种ImageNet预训练模型并用Grad-CAM/LIME等解释，DenseNet121达99.4%准确率与0.999 AUC。

[阅读原文](https://arxiv.org/abs/2610.37026)

## 内容

arXiv:2610.37026v1 Announce Type: cross
Abstract: Deep learning shows promise for breast cancer diagnosis, but limited interpretability hinders clinical adoption. We benchmark ten ImageNet-pretrained models (ResNet50, VGG19, InceptionV3, DenseNet121, Xception, MobileNetV2, EfficientNet, ConvNeXt, ViT, and Swin Transformer) for benign-versus-malignant classification on the BreakHis histopathology dataset using a patient-level split, and explain their predictions with Grad-CAM, LIME, Integrated Gradients, and LRP. DenseNet121 performed best, with 99.4% test accuracy and an AUC-ROC of 0.999, and significantly outperformed all other models (p < 0.001). Transformer-based models trailed the CNNs. The explanations consistently highlighted nuclei-rich and glandular regions of diagnostic relevance. Combining transfer learning with explainable AI can thus yield accurate, interpretable tools for breast cancer diagnosis.
