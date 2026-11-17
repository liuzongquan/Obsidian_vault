---
title: "Mem2Fair: Online Fairness Control for Text-to-Video Generation via Fair Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19215"
tags: ["Mem2Fair", "文本生成视频", "公平性"]
---

# Mem2Fair: Online Fairness Control for Text-to-Video Generation via Fair Memory

提出免训练即插即用框架Mem2Fair，用推理时视频反馈和公平记忆在线控制T2V人口属性偏差。

[阅读原文](https://arxiv.org/abs/2611.19215)

## 内容

arXiv:2611.19215v1 Announce Type: new
Abstract: Text-to-video (T2V) generation models can produce systematically unfair demographic outcomes when prompts leave protected attributes unspecified. For example, prompts describing nurses without specifying gender may disproportionately generate videos depicting female nurses. Mitigating unfairness in T2V generation is particularly challenging: training-based methods that modify model internals require architecture-specific access and risk disrupting temporal consistency, while sampling-based methods often incur costly pre-deployment video generation. We present the first conditional online approachability formulation of attribute-level fairness for T2V generation. Building on this formulation, we introduce Mem2Fair, a plug-and-play framework that maintains concept-conditioned Fair Memory. Using generated videos at inference time as feedback, Mem2Fair selects prompt-level attribute interventions based on the deviation from each concept's prescribed fairness target, without training or separate pre-deployment sampling. Experiments demonstrate that Mem2Fair consistently improves fairness over the unmodified generator and existing baselines across multiple demographic attributes, prompt settings, and target distributions, while maintaining comparable prompt-video alignment and video quality. We further demonstrate its effectiveness on commercial black-box T2V models.
