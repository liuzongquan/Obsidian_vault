---
title: "EponaX: Recipes for Training and Deploying World-Action Models in the Real World"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35081"
tags: ["EponaX", "世界动作模型", "NAVSIM"]
---

# EponaX: Recipes for Training and Deploying World-Action Models in the Real World

提出EponaX世界动作模型，NAVSIM v1上PDMS达91.9，GRPO后92.5，实车10Hz规划。

[阅读原文](https://arxiv.org/abs/2611.35081)

## 内容

arXiv:2611.35081v1 Announce Type: new
Abstract: World-action models promise to turn predictive scene representations directly into driving decisions. Deploying these models on real vehicles requires processing multi-camera context and long-horizon dynamics within the onboard computation budget. The planner must also retrieve the right evidence as its trajectory hypothesis evolves. We introduce EponaX, which scales world-action modeling by rethinking how driving evidence is represented and converted into action. Our approach preserves fine-grained visual evidence, compresses calibrated surround observations into a compact multi-view representation, and jointly models these visual features with semantically aligned structured navigation. Predicting future appearance, geometry, and semantics during training encourages the shared backbone to encode long-horizon scene dynamics, while deployment retains only the trajectory pathway. For action generation, EponaX couples a compact trajectory latent with the complete backbone hierarchy, while TrajLoop updates block-local conditions as the trajectory hypothesis evolves. Trained on approximately 35K hours of real-world driving data, EponaX achieves 91.9 PDMS on NAVSIM v1 before GRPO and 92.5 PDMS after GRPO. On NAVSIM v2, it achieves 91.8 EPDMS on navtest after GRPO and a combined 48.3 EPDMS on navhard. EponaX sustains onboard planning at 10 Hz over approximately 240 km across four urban routes, averaging 3-5 safety-related driver interventions per 100 km.
