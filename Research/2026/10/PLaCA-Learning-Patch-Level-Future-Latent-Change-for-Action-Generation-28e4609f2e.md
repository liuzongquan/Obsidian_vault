---
title: "PLaCA: Learning Patch-Level Future Latent Change for Action Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27657"
tags: ["PLaCA", "VLA", "未来潜变化"]
---

# PLaCA: Learning Patch-Level Future Latent Change for Action Generation

PLaCA预测patch级未来潜变化并注入动作生成，LIBERO-Long成功率提升5点。

[阅读原文](https://arxiv.org/abs/2610.27657)

## 内容

arXiv:2610.27657v1 Announce Type: cross
Abstract: Vision-Language-Action (VLA) models generate robot actions from visual observations and language instructions, but effective manipulation also requires anticipating how the environment will change. Existing world-action models explore future image prediction and latent dynamics modeling. However, generating complete future images can be computationally expensive, while highly compressed latent representations may obscure local changes. To address these challenges, we propose PLaCA, a world-to-action framework built around future latent change. PLaCA directly predicts spatially structured patch-level future latent change from the current multimodal input, preserving local information about expected environmental changes. We introduce patch-level change-aware supervision to emphasize regions undergoing larger changes and a future-to-action interface that explicitly incorporates predicted future latent change into action generation. Experiments on LIBERO-Long show that PLaCA achieves a 79.0% success rate, improving upon the Action-only baseline by 5.0 percentage points. On CALVIN, PLaCA improves the average sequence length from 2.784 to 3.564. These improvements are achieved while updating only 2.95% of the model parameters during the second training stage, demonstrating the effectiveness of future latent change modeling for downstream robotic manipulation.
