---
title: "Inject Where It Matters: Objective-Dependent Feature Control in Rectified-Flow Image Editing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25811"
tags: ["FLUX编辑", "特征注入", "REINFORCE"]
---

# Inject Where It Matters: Objective-Dependent Feature Control in Rectified-Flow Image Editing

研究FLUX编辑中源特征注入位置与block选择，用REINFORCE按目标选Top-K。

[阅读原文](https://arxiv.org/abs/2611.25811)

## 内容

arXiv:2611.25811v1 Announce Type: new
Abstract: Many prompt-driven FLUX editing methods rely on injecting source features into target-conditioned generation, creating an inherent trade-off between source preservation and the desired edit. We address this problem by controlling where source features are injected and which transformer blocks are used. First, we introduce adaptive masks that spatially gate feature injection using differences between source- and target-conditioned block outputs at matched inversion states. Second, we use REINFORCE to select Top-K injection blocks under different preservation-editability objectives. The selected blocks are fixed at inference and require no online search. On PIE-Bench with FLUX.1-dev, spatial masking controls the alignment-preservation trade-off. On 60 validation examples, a learned nine-block set gives lower whole-image LPIPS than the 18-block RF-Edit set within the same masked pipeline, with slightly lower alignment. Among 50 random nine-block sets, it has the lowest LPIPS but not the highest reward. Separate objective sweeps reveal different block preferences for preservation and alignment.
