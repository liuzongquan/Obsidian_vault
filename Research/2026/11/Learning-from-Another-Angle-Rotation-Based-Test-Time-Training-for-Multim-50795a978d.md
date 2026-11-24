---
title: "Learning from Another Angle: Rotation-Based Test-Time Training for Multimodal Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28972"
tags: ["测试时训练", "图像旋转", "MLLM"]
---

# Learning from Another Angle: Rotation-Based Test-Time Training for Multimodal Large Language Models

论文提出RoTTT，用预测图像旋转角作为自监督信号做测试时训练，提升多模态模型在分布偏移下的表现。

[阅读原文](https://arxiv.org/abs/2611.28972)

## 内容

arXiv:2611.28972v1 Announce Type: new
Abstract: Multimodal Large Language Models (MLLMs) achieve strong performance on vision-language tasks but often remain vulnerable to distribution shifts due to their fixed parameters during inference. While Test-Time Training (TTT) offers a pathway for dynamic adaptation, existing approaches suffer from prohibitive computational overhead due to multiple sampling and the risk of error reinforcement from biased self-generated supervision. In light of this view, we propose RoTTT (Rotation-based Test-Time Training), a simple and efficient TTT approach that enables instance-specific refinement at inference time. For each test instance, RoTTT performs a small number of gradient updates by predicting the rotation angle of the input image. The known rotation angles naturally serve as a reliable self-supervised signal, enabling lightweight and stable adaptation without requiring additional annotations. Extensive experiments across multiple vision-language benchmarks demonstrate that RoTTT consistently improves performance across different MLLMs, providing a practical and efficient paradigm for on-the-fly MLLM adaptation.
