---
title: "G2GTS: Role-Aware Multimodal Time-Series Forecasting via Sequential Factual Grounding and Predictive Guidance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05442"
tags: ["G2GTS", "多模态时序预测", "双叙事融合"]
---

# G2GTS: Role-Aware Multimodal Time-Series Forecasting via Sequential Factual Grounding and Predictive Guidance

G2GTS将文本拆为事实与预测两类叙事并顺序融合，在Time-MMD九个领域验证有效性。

[阅读原文](https://arxiv.org/abs/2612.05442)

## 内容

arXiv:2612.05442v1 Announce Type: new
Abstract: Recent multimodal approaches have incorporated textual information into time-series forecasting. However, most existing methods either use text as prompts or simply fuse it with time-series representations, implicitly assuming that all textual information is equally informative. We hypothesize that the usefulness of textual information depends on its semantic role and that different narratives should therefore be modeled differently during the forecasting process. Text may be redundant when historical observations are already sufficient, while noisy textual information may even degrade forecasting performance. To address this issue, we propose G2GTS (Grounding-to-Guidance Time-Series forecasting). G2GTS separates textual information into factual (grounding) and predictive (guidance) narratives, and introduces a two-stage sequential fusion framework together with a novel Dual-Narrative Integration (DNI) loss to jointly learn cross-modal alignment and role-conditioned disentanglement. Furthermore, a noise-aware gating mechanism adaptively regulates the predictive guidance signal through contrastive learning with perturbed textual representations. Collectively, these components provide a principled framework for addressing when, what, and how textual information should be incorporated into forecasting. Extensive experiments on the Time-MMD benchmark demonstrate the effectiveness of G2GTS across nine domains and eight forecasting backbones. Code is provided in the supplementary material.
