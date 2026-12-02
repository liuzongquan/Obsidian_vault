---
title: "Comparative Evaluation of CNN, CNN-LSTM, and CNN-AGRU Architectures for Encrypted Network Traffic Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00227"
tags: ["加密流量分类", "CNN-AGRU", "USTC-TFC2016"]
---

# Comparative Evaluation of CNN, CNN-LSTM, and CNN-AGRU Architectures for Encrypted Network Traffic Classification

比较CNN、CNN-LSTM与CNN-AGRU加密流量分类，多分类最高94.60%。

[阅读原文](https://arxiv.org/abs/2612.00227)

## 内容

arXiv:2612.00227v1 Announce Type: cross
Abstract: The increasing adoption of encryption protocols has made network traffic classification more challenging by limiting the effectiveness of traditional payload inspection techniques. Deep learning provides an alternative approach by learning discriminative patterns from available traffic representations without requiring decryption of application content. This study presents a comparative evaluation of three deep learning architectures for encrypted network traffic classification: Convolutional Neural Networks (CNNs), CNN combined with Long Short-Term Memory (CNN-LSTM), and CNN combined with an Attention-based Gated Recurrent Unit (CNN-AGRU). The experiments use the USTC-TFC2016 dataset and consider two traffic representations: Flow+L7 and Session+L7. Application-layer payload bytes are standardized to 784 bytes through truncation or zero-padding and transformed into 28 x 28 grayscale images for model training and evaluation. The classification tasks include binary classification of benign and malicious traffic and multi-class classification of individual application and malware categories. The results show that all three architectures achieve binary classification accuracy above 99.9% across both traffic representations. For multi-class classification, CNN-AGRU achieves the highest reported accuracy, reaching 94.60% with Flow+L7 and 91.34% with Session+L7. These findings indicate the potential of combining convolutional feature extraction with attention-based recurrent modelling for multi-class encrypted traffic classification. Further evaluation using independent datasets, controlled ablation experiments, and computational efficiency measurements is required to assess generalization and practical deployment suitability.
