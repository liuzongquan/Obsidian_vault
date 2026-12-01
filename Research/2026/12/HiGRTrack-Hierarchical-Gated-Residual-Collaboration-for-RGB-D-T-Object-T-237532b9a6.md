---
title: "HiGRTrack: Hierarchical Gated Residual Collaboration for RGB-D-T Object Tracking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39786"
tags: ["HiGRTrack", "RGB-D-T跟踪", "多模态融合"]
---

# HiGRTrack: Hierarchical Gated Residual Collaboration for RGB-D-T Object Tracking

分层门控残差框架协调RGB、深度与热成像三模态，在RGBDT500取得0.759 AUC。

[阅读原文](https://arxiv.org/abs/2611.39786)

## 内容

arXiv:2611.39786v1 Announce Type: cross
Abstract: RGB-D-T tracking combines appearance, geometry, and thermal contrast, providing complementary evidence for target localization under diverse conditions. However, the three modalities play different roles, and their useful information varies across targets, regions, and frames. Direct fusion can weaken reliable RGB representations and mix redundant responses from depth and thermal inputs. We propose HiGRTrack (Hierarchical Gated Residual Tracking), a hierarchical collaboration framework that coordinates the three modalities according to their roles. First, frozen DINOv3 features enrich RGB semantics, and a residual gate controls their contribution to the tracker tokens. In parallel, a bidirectional residual interaction processes depth and thermal features, while spatial and channel routing selects their contributions. The calibrated representations are then delivered to a frozen tracking backbone through recurrent deep prompts. Experiments on RGBDT500 show that HiGRTrack achieves 0.759 AUC and 0.804 DP, and ablation results support the complete configuration.
