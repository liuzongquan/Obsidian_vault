---
title: "VT-MUSE: Multimodal Unified Sequential Visuotactile Representation Learning for Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.21290"
tags: ["VT-MUSE", "视触觉", "操作策略"]
---

# VT-MUSE: Multimodal Unified Sequential Visuotactile Representation Learning for Manipulation

提出VT-MUSE视触觉序列表征学习框架，仿真任务较最强基线提升11个百分点。

[阅读原文](https://arxiv.org/abs/2608.21290)

## 内容

arXiv:2608.21290v4 Announce Type: replace-cross
Abstract: We propose VT-MUSE, a Multimodal Unified SEquential representation learning framework for visuotactilemanipulation. Existing approaches often encode visual and tactile observations independently before fusion, limiting their ability to capture fine-grained cross-modal dependencies. Moreover, most methods focus on observations at the current time step and overlook the temporal evolution of contact. VT-MUSE addresses both limitations through a two-stage representation learning framework. In Stage I, modality specific encoders are jointly adapted via cross-modal temporal alignment and masked-view consistency. In Stage II, a conditional variational latent model processes masked visual sequences together with full tactile histories. Auxiliary decoders reconstruct the masked recent visual observations and predict tactile depth changes, encouraging the latent representation to retain both global visual context and local contact dynamics. The learned representation is subsequently integrated into a lightweight Transformer policy through gated cross-attention. On the simulation benchmark, VT-MUSE outperforms the strongest baseline evaluated on all tasks by 11 percentage points and also achieves substantial improvements in real-world experiments.
