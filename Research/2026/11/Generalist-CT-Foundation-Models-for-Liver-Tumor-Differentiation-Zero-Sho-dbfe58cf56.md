---
title: "Generalist CT Foundation Models for Liver Tumor Differentiation: Zero-Shot Evaluation and Linear Probing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24122"
tags: ["CT基础模型", "肝脏肿瘤", "线性探针"]
---

# Generalist CT Foundation Models for Liver Tumor Differentiation: Zero-Shot Evaluation and Linear Probing

评估RADAR与Merlin两个通用CT基础模型的肝肿瘤鉴别能力，零样本准确率54.4%-60.9%，冻结特征线性探针在四期特征下提升至79.9%。

[阅读原文](https://arxiv.org/abs/2611.24122)

## 内容

arXiv:2611.24122v2 Announce Type: replace-cross
Abstract: Generalist CT foundation models detect many findings with high performance, but their ability to differentiate detected tumors remains largely unevaluated. We assessed the zero-shot ability of two generalist models, RADAR and Merlin, to differentiate liver tumors and the feasibility of adapting them with linear classifiers on frozen features, without tumor segmentation. This retrospective study used two public CT datasets: a single-institution four-phase dataset of 517 patients (hepatocellular carcinoma, intrahepatic cholangiocarcinoma, breast and colorectal cancer liver metastases, and hemangioma) and an external arterial phase dataset (82 patients), with examination-level classification. In the zero-shot setting, RADAR achieved an accuracy of 54.4% (95% CI: 49.9, 58.8) and predicted 31% (129 of 421) of malignant tumors as hemangioma. Linear probing of the same portal venous phase increased accuracy by 21.7 percentage points (95% CI: 17.2, 26.3); with four-phase features, accuracy was 79.9% (95% CI: 76.6, 83.4), and 1% (five of 421) of malignant tumors were predicted as hemangioma. Merlin achieved 60.9% (95% CI: 56.9, 65.0). Externally, RADAR zero-shot achieved 72.0% (95% CI: 62.2, 80.5); the transferred classifier achieved 65.9% (95% CI: 54.9, 75.6) with no malignant tumors predicted as hemangioma, and 76.8% (95% CI: 67.1, 85.4) after cross-validated local recalibration, with six of 47 predicted as hemangioma. Linear probing of frozen CT foundation model features, without tumor segmentation, improved examination-level liver tumor classification; externally, local recalibration increased accuracy but also malignant tumors classified as hemangioma.
