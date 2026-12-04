---
title: "Similar yet Better Apart: Learning Routable and Specialized CLIP Experts for General Continual Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05488"
tags: ["MOSAIC", "持续学习", "CLIP专家"]
---

# Similar yet Better Apart: Learning Routable and Specialized CLIP Experts for General Continual Learning

提出MOSAIC按类间亲和与竞争组织CLIP专家，在Si-Blurry协议下平衡路由与专业化且无需回放历史图像。

[阅读原文](https://arxiv.org/abs/2612.05488)

## 内容

arXiv:2612.05488v1 Announce Type: cross
Abstract: Pretrained vision-language models have shown strong continual adaptation under well-defined task sessions, yet real-world data often arrive as evolving online streams. In general continual learning, blurry task boundaries and unavailable task identities make the organization and routing of specialized experts particularly challenging. Existing methods commonly organize experts around temporal sessions, even though when a class appears does not necessarily indicate where it belongs. A natural alternative is to group similar classes together, but our empirical study reveals a counterintuitive dilemma: similar classes make an expert easy to route but hard to specialize, whereas diverse classes make it easy to specialize but hard to route. This exposes an intrinsic routability-specialization trade-off. In this work, we propose MOSAIC, an innovative approach for the Mapping and Organization of Specialized experts via Affinity and Inter-class Competition. MOSAIC preserves visual-semantic affinity for reliable routing while dispersing strongly competing classes to facilitate within-expert discrimination. It further combines an early-frozen shared basis with paired vision-language experts and routes each input by mapping its class posterior through a fixed class-to-expert assignment. Extensive experiments under the Si-Blurry protocol demonstrate that MOSAIC effectively balances routing and specialization, achieving strong general continual learning performance without replaying historical raw images, while an offline ensemble of its learned experts improves zero-shot transfer over frozen CLIP without any target-domain training.
