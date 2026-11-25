---
title: "NativeDrive: Native Multimodal Foundations for Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32216"
tags: ["NativeDrive", "自动驾驶", "原生多模态"]
---

# NativeDrive: Native Multimodal Foundations for Autonomous Driving

NativeDrive基于原生多模态骨干做驾驶策略学习，用密集语义编辑监督，NAVSIM上具竞争力。

[阅读原文](https://arxiv.org/abs/2611.32216)

## 内容

arXiv:2611.32216v1 Announce Type: new
Abstract: Autonomous driving requires semantic understanding and fine-grained scene perception for precise action prediction. Vision-language-action models (VLAs) inherit semantic priors, but low-dimensional action labels provide limited structural supervision. Some studies extend VLAs with visual generation tasks or adopt video-based world-action models (WAMs), but both approaches introduce appearance-reconstruction overhead, which is less relevant to planning. Native multimodal models offer an alternative to unify understanding and generation within one backbone. On this basis, we propose NativeDrive, a native encoder-free multimodal driving framework adapting the unified backbone for policy learning and introduce a dense supervision task tailored to driving. The Native Action Interface reuses the understanding expert's token-prediction interface for the discrete policy and adapts the generation expert for continuous policy. Driving Semantic Editing reuses the generation expert's editing capability for dense scene-structure supervision during training, while inference runs only the selected planning policy. NativeDrive achieves competitive planning performance among unified understanding-and-generation models on NAVSIM v1 and v2, with ablations validating its components' effectiveness. Code will be released.
