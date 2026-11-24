---
title: "Robust Trajectory Prediction Under Sensing and V2X Noise: Evaluation and Mitigation Strategies"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28128"
tags: ["轨迹预测", "V2X噪声", "鲁棒性"]
---

# Robust Trajectory Prediction Under Sensing and V2X Noise: Evaluation and Mitigation Strategies

评估五种轨迹预测模型对感知噪声敏感性，重训练噪声增强数据将退化压至1.5倍内。

[阅读原文](https://arxiv.org/abs/2611.28128)

## 内容

arXiv:2611.28128v1 Announce Type: new
Abstract: Anticipating the future behavior of surrounding objects is key for the safe and efficient navigation of autonomous vehicles. State-of-the-art Transformer-based interaction-aware trajectory prediction models are typically trained and evaluated on large-scale, highly curated datasets obtained by filtering any object detection and tracking noise through extensive offline post-processing. However, in real-world deployments, the detected objects' state (position, heading, and speed) estimates are inherently affected by sensing and localization uncertainties. These uncertainties can be even higher for connected and automated vehicles receiving information from other road users through Vehicle-to-Everything (V2X) communications. In this paper, we first investigate the sensitivity of five state-of-the-art Transformer-based interaction-aware trajectory prediction models to realistic noisy object state estimates. Numerical results show that prediction accuracy degrades by up to a 6x factor as the noise level increases, highlighting the models' sensitivity to the mismatch between the noise conditions encountered during training and those experienced at deployment. We then show that retraining models on a more realistic noise-augmented dataset is a more effective strategy to mitigate the impact of noisy object state estimates on trajectory prediction accuracy than using denoising modules at the input. Retrained models limit the prediction accuracy degradation below a 1.5x factor. The noise-augmented dataset is openly released to support further research.
