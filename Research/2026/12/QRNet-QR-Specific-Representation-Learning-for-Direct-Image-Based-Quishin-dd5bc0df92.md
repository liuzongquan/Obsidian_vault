---
title: "QRNet: QR-Specific Representation Learning for Direct Image-Based Quishing Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38069"
tags: ["QRNet", "二维码钓鱼", "图像检测"]
---

# QRNet: QR-Specific Representation Learning for Direct Image-Based Quishing Detection

提出不解码URL的图像级二维码钓鱼检测网络QRNet，测试集准确率90.53%，优于12个基线。

[阅读原文](https://arxiv.org/abs/2611.38069)

## 内容

arXiv:2611.38069v1 Announce Type: cross
Abstract: QR codes are widely used for payments, authentication, advertising and information sharing, yet their visual form hides destination links and makes phishing attacks difficult to recognize. This study presents QRNet, a novel image-based deep learning architecture for detecting QR code phishing attacks or quishing, without decoding the embedded URL. QRNet was trained and evaluated on 1,005,738 QR images resized to ($224 \times 224$) pixels. QRNet achieved, on the test set, 90.53% accuracy, 93.23% precision, 89.98% recall, a 91.58% F1-score, a 90.37% macro-F1 score and a 96.81% ROC-AUC. QRNet numerically and statistically outperformed all twelve evaluated machine learning and deep learning baselines, including XGBoost, LightGBM, ResNet50, DenseNet121, EfficientNetB0 and a YOLO-based classifier. Its improvement over the strongest baseline was also highly significant according to DeLong test ($p = 5.36 \times 10^{-47}$) and McNemar test ($p = 3.66 \times 10^{-30}$). Robustness was evaluated under 27 distorted conditions involving blur, noise, JPEG compression, brightness and contrast changes, resizing, downscaling and occlusion, where QRNet remained stable under most distortions. Structural transfer experiments achieved macro-F1 scores of 97.56% for mask pattern detection and 97.62% for QR version detection, indicating that the learned representation captures meaningful QR specific structural information and can support tasks beyond phishing detection. For explainability analysis, QRNet decisions were examined using Grad-CAM, occlusion sensitivity, Integrated Gradients, LIME, local SHAP and global SHAP. Finally, QRNet was evaluated on an independent external dataset, showing strong zero-shot performance and further improvement after supervised fine-tuning, highlighting its ability to generalize and to adapt to unseen QR code images.
