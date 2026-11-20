---
title: "MultiBinder: Preventing Multi-Subject Identity Leakage in Personalized Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26164"
tags: ["MultiBinder", "个性化视频", "身份泄漏"]
---

# MultiBinder: Preventing Multi-Subject Identity Leakage in Personalized Video Generation

提出MultiBinder先绑定后叙事范式，用实体感知Q-Former与MLLM编排缓解多主体身份泄漏。

[阅读原文](https://arxiv.org/abs/2611.26164)

## 内容

arXiv:2611.26164v1 Announce Type: new
Abstract: Personalized video generation faces a significant scalability challenge: as the number of custom subjects increases, existing methods suffer from severe identity leakage and semantic entanglement, resulting in videos with blended attributes and incoherent narratives. We identify that this stems from a lack of explicit binding between textual entity phrases and their corresponding visual patterns prior to fusion in diffusion models. To address this, we propose MultiBinder, a novel framework built on a ``bind-then-narrate'' paradigm. Our approach introduces a two-stage conditioning process before video diffusion. First, Cross-modal Entity Binding devises an entity-aware Q-Former to extract identity-centric features from each subject's reference image and tightly align them with its unique entity phrase, yielding disentangled ``identity tokens.'' Second, a Multimodal Large Language Model (MLLM) acts as a ``narrative director'' in the Narrative-Aware Subject Arrangement stage, capturing the action of each subject from the text prompt and synthesizes contextualized subject features that encapsulate ``who is doing what'' and preserve role-specific distinctions. These features are then injected into a video diffusion model via dedicated conditioning pathways, ensuring precise attribute allocation. Extensive experiments on both general and newly curated multi-subject benchmarks show that MultiBinder significantly outperforms existing methods in multi-subject identity fidelity.
