---
title: "A domain-general framework for factual-unit extraction and accident-process role classification"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.22081"
tags: ["事实单元抽取", "事故叙事", "LoRA"]
---

# A domain-general framework for factual-unit extraction and accident-process role classification

用LoRA适配SaT切分事实单元并分类事故过程角色，在17927条法语事故叙事上验证。

[阅读原文](https://arxiv.org/abs/2609.22081)

## 内容

arXiv:2609.22081v3 Announce Type: replace
Abstract: Occupational accident narratives provide detailed descriptions of the circumstances in which accidents occur and how they unfold. However, approaches relying on entire narratives or sentences as units of analysis may combine distinct facts, making it difficult to recover their individual roles in the accident process. Differences in reporting practices across industrial domains further complicate this task. In this paper, we propose a two-stage framework for factual-unit extraction and accident-process role classification under domain shift. The first stage adapts Segment Any Text (SaT), a pretrained sentence-segmentation model, to identify factual-unit boundaries using supervised learning with low-rank adaptation (LoRA). The second assigns accident-process roles to the extracted units, comparing fixed pretrained representations, joint classification training and supervised representation learning. The framework is evaluated on 17,927 French occupational accident narratives from six domains using a multi-source leave-one-domain-out protocol. On unseen domains, adapting SaT substantially improves factual-unit extraction over pretrained segmentation, in every held-out domain, and this improvement carries over to the joint recovery of factual units and their roles. Boundary estimation has a larger effect on the final representation than the choice of role-classification strategy. The framework thus provides a basis for analysing recurrent accident circumstances across reporting domains.
