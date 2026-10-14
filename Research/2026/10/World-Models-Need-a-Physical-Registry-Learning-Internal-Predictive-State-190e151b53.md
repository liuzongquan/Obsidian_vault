---
title: "World Models Need a Physical Registry: Learning Internal Predictive States for Physically Plausible World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16365"
tags: ["物理注册表", "视频世界模型", "物理一致性"]
---

# World Models Need a Physical Registry: Learning Internal Predictive States for Physically Plausible World Models

提出Physical Registry作为视频DiT内可读预测状态，仅增0.45%参数即提升物理一致性分数。

[阅读原文](https://arxiv.org/abs/2610.16365)

## 内容

arXiv:2610.16365v1 Announce Type: new
Abstract: Video world models must generate physically plausible futures, not just realistic frames. Existing approaches typically use semantic, physical, or predictive information to guide the visual generation stream, leaving a fundamental question: where inside the generator should predictions of scene evolution live? Standard video tokens jointly encode appearance and dynamics, but provide no distinct state for learning and reading predictive dynamics. We answer this question with the Physical Registry: temporally grounded registry slots inside a video DiT that are initialized from an observation-conditioned forecast, co-evolve with video tokens, and receive future-representation supervision, making predictive dynamics an explicit, readable state of the generator. In a controlled comparison of predictive-state interfaces on Physics-IQ Verified, Physical Registry improves vanilla fine-tuning by 9.9/8.7 points on I2V/V2V, the largest gain among the interfaces we compare. Across all Cosmos and WAN backbones, Physical Registry improves Physics-IQ Verified scores. With only 0.45% additional parameters, it enables Cosmos 3 Nano 16B to surpass the published I2V score of Cosmos 3 Super 64B (43.56 vs. 42.7). On WorldModelBench, it also improves physical adherence and the total score for all four evaluated backbones. Because the registry becomes candidate-specific while remaining readable, the Physical Registry Selector (PRS) ranks emerging futures by how far their intermediate registry readouts depart from the shared forecast before full denoising is complete. Across four backbones, this selection improves I2V scores by 5.6-15.9% without completed-video external scoring. Together, these results support a broader principle: dynamics prediction should live as an explicit model state that co-evolves with the video representation. Project page: https://grainsack.github.io/physical-registry/
