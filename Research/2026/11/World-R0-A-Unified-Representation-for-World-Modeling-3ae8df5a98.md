---
title: "World-R0: A Unified Representation for World Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37003"
tags: ["World-R0", "世界模型", "因果表示"]
---

# World-R0: A Unified Representation for World Modeling

World-R0提出支持因果更新的统一世界表示，在视频、动作和3D场景生成任务验证并保持理解能力。

[阅读原文](https://arxiv.org/abs/2611.37003)

## 内容

arXiv:2611.37003v1 Announce Type: new
Abstract: World models support video generation, action generation, and 3D scene generation, but these tasks often rely on different visual representations. Existing methods adapt foundation representations separately for each task, hindering a unified, reusable interface and potentially discarding information. We propose World-R0, a general-purpose world representation that supports causal updates and serves as a unified interface across world-modeling tasks. We compare representation adaptation strategies and develop a simple yet effective post-training approach based on asymmetric distillation. A causal encoder is supervised by a bidirectional video teacher with full spatiotemporal context and an image teacher that processes frames independently. It captures temporal dynamics and fine-grained semantics while accessing only current and past frames. Across five frozen-encoder probing tasks, World-R0 achieves performance broadly comparable to bidirectional V-JEPA2.1-L, while supporting causal updates and temporal compression. We also find that generation quality depends on the alignment between the noise schedule and the representation's energy distribution. Based on feature covariance spectra and feature recoverability after noise addition, we propose feature-energy-aware shift modulation to adapt the noise schedule to each representation. Finally, we evaluate World-R0 on three types of world-modeling tasks. For video generation, it obtains gFVD scores of 114.96, 66.07, and 51.51 on UCF101, Diving48, and K600, outperforming V-RAE under matched DiT settings on all three datasets. For action generation, it achieves a 97.75% average success rate on LIBERO. For 3D Gaussian scene generation, it achieves a gFVD of 93.21 on RE10K without explicit camera-pose inputs. These results show that World-R0 supports video, action, and 3D scene generation while retaining its understanding capabilities.
