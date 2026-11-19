---
title: "Choosing the Right Representations: Task-Aware Fusion for Multimodal Materials Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24641"
tags: ["TCAF", "材料语言模型", "多编码器融合"]
---

# Choosing the Right Representations: Task-Aware Fusion for Multimodal Materials Language Models

提出任务条件注意力融合TCAF，按目标性质自适应组合CHGNet与Zatom-1中间层特征，RMSE最多低47.8%且训练时间减半。

[阅读原文](https://arxiv.org/abs/2611.24641)

## 内容

arXiv:2611.24641v1 Announce Type: cross
Abstract: Multimodal language models for materials science rely on effective mechanisms for incorporating three-dimensional structural representations. MatterChat addresses this challenge using a large bridge module between a pretrained structural encoder and the LLM, together with a separate contrastive alignment stage. We instead ask whether this bridge can adaptively select and combine representations from multiple structural encoders according to the target property. We find that supervised and generative material encoders provide complementary information for property prediction. We found that, for Zatom-1, this information is not concentrated in the final layer. Instead, the most informative representations occur at different depths depending on the target property. This motivates Task-Conditioned Attention Fusion (TCAF), a lightweight attention-based bridge that uses task-conditioned latent queries to combine CHGNet features with intermediate Zatom-1 representations. The bridge is trained directly on downstream prediction tasks, allowing representation selection and material-language alignment to be learned jointly without separate contrastive pretraining. Across classification and regression tasks, TCAF outperforms MatterChat, with up to 47.8% lower RMSE, while using substantially fewer trainable parameters and halving the overall training time. Further experiments incorporating UMA-S demonstrate TCAF's flexibility across encoder combinations, with the three-encoder configuration achieving the highest macro-average classification accuracy of 89.61%.
