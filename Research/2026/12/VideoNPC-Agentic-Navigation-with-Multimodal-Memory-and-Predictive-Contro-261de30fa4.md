---
title: "VideoNPC: Agentic Navigation with Multimodal Memory and Predictive Control for Long-Video Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35465"
tags: ["VideoNPC", "多模态记忆", "预测式检索"]
---

# VideoNPC: Agentic Navigation with Multimodal Memory and Predictive Control for Long-Video Understanding

提出长视频理解代理框架VideoNPC，结合多模态导航记忆与模型预测式检索控制，在EgoSchema等基准上较代理基线相对提升5.4%。

[阅读原文](https://arxiv.org/abs/2611.35465)

## 内容

arXiv:2611.35465v2 Announce Type: replace-cross
Abstract: Agentic long-video understanding requires an agent to locate sparse, temporally distributed evidence to answer complex questions. Despite advances, existing video agents commonly rely on text-centric, flat memories and select actions myopically, without evaluating whether an action can reduce uncertainty in subsequent retrieval steps before executing it. In this paper, we propose VideoNPC, an agentic Navigation framework that includes a multimodal navigational memory with Predictive Control for long-video understanding. To organize long videos for relational navigation, the memory consists of a multimodal index that encodes visual streams and text captions into a unified space and a locator-concept-evidence graph that retrieves multifaceted and grounded relations. In parallel, we introduce model predictive retrieval control (MPRC), which asks the agent to plan candidate proposals and tool-execution actions and then selects one for execution using a verifier that evaluates the expected utility gain estimated by a dynamics model. Unlike conventional direct reason-then-act pipelines, MPRC anticipates downstream information consequences through receding-horizon planning. Experiments on EgoSchema, LVBench, VideoMME, and LongVideoBench demonstrate that VideoNPC achieves relative improvements of 5.4% over agentic baselines and 7.8% over its strongest base model, highlighting the benefits of combining multimodal navigational memory with uncertainty-aware receding-horizon planning.
