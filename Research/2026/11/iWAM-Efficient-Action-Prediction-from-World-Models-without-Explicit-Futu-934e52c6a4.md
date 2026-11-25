---
title: "iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33141"
tags: ["世界动作模型", "单次前向", "机器人控制"]
---

# iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction

提出iWAM，利用流匹配可逆动力学与双向流映射，仅一次视频骨干前向即可为动作策略提供有效条件特征。

[阅读原文](https://arxiv.org/abs/2611.33141)

## 内容

arXiv:2611.33141v1 Announce Type: cross
Abstract: World-action models (WAMs) build policies on pretrained video-generation models, on the premise that predicting how a scene evolves helps determine how to act. However, generating future scenes is expensive for real-time control. This motivates efficient proxies for future imagination, but how to train such proxies without sacrificing action-prediction quality remains unclear. An effective proxy need not generate a high-resolution frame; it only needs to provide enough information to distinguish between possible futures. This leads to the design principle behind iWAM: rather than denoising an entire future frame, can we condition the action policy on intermediate features from a single video-model evaluation? We show that the answer is yes. Exploiting the reversible dynamics of flow-matching models, we invert each training future into the corresponding latent noise vector. However, a single velocity evaluation at this latent does not necessarily yield informative features for action prediction. We therefore learn a bidirectional flow map that amortizes future-generation computation, enabling a single model evaluation to provide effective conditioning features. At inference, we sample a latent noise vector from the prior and condition the policy using just one video-backbone forward pass. Across simulated benchmarks and real robots, iWAM recovers the generalization benefits of WAMs while substantially reducing its inference cost.
