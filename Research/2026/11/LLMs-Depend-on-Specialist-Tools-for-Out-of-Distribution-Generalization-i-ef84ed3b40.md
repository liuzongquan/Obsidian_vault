---
title: "LLMs Depend on Specialist Tools for Out-of-Distribution Generalization in MS/MS Structural Elucidation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03308"
tags: ["MS/MS解析", "工具增强", "OOD泛化"]
---

# LLMs Depend on Specialist Tools for Out-of-Distribution Generalization in MS/MS Structural Elucidation

构建100种分析物基准发现前沿LLM在分布外MS/MS结构解析仅2%准确率，接入从头结构生成工具后可升至38%。

[阅读原文](https://arxiv.org/abs/2611.03308)

## 内容

arXiv:2611.03308v1 Announce Type: cross
Abstract: A frontier language model was recently reported to solve 1D NMR structural elucidation without tools. We ask whether this capability transfers to tandem mass spectrometry (MS/MS) in the de novo setting, where the model must propose a structure directly from the spectrum without a candidate list or reference library. To separate reasoning from recall, we build a 100-analyte benchmark from MassSpecGym, split by each analyte's textual footprint into in-distribution (well documented in literature) and out-of-distribution (essentially undocumented) arms. We hold the model, harness, and output format fixed and vary only the LLM's access to domain-specific tools. Without tools, a frontier LLM reaches 52% Top-1 accuracy in-distribution but only 2% out-of-distribution. Only access to de novo structure generators improves out-of-distribution accuracy, raising it to as much as 38% Top-1, and the resulting agent outperforms the standalone de novo models both in and out of distribution. These results suggest that LLMs are not effective at de novo MS/MS structural elucidation on their own, and that further gains depend on the specialist tools available to the agent rather than on the LLM itself.
