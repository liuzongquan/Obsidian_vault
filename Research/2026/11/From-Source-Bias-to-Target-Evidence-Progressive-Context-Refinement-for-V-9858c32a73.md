---
title: "From Source Bias to Target Evidence: Progressive Context Refinement for Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36077"
tags: ["HC-ICL", "上下文精炼", "视觉语言模型"]
---

# From Source Bias to Target Evidence: Progressive Context Refinement for Vision-Language Models

提出混合上下文ICL设定与PACE框架，整合分布外有标注和分布内无标注支持集。

[阅读原文](https://arxiv.org/abs/2611.36077)

## 内容

arXiv:2611.36077v1 Announce Type: cross
Abstract: Large Vision-Language Models (LVLMs) have demonstrated strong reasoning capabilities through In-Context Learning (ICL), performing novel tasks via few-shot demonstrations without parameter updates. However, the success of current ICL heavily relies on the independent and identically distributed (IID) assumption, requiring fully annotated support sets that share the same distribution as the test queries. In open-world applications, this ideal condition is frequently violated, leading to a critical yet underexplored challenge: the inherent ``imperfection'' of available support data. To bridge this gap, we formalize a novel and practical ICL setting termed Hybrid-Context ICL (HC-ICL), which constructs a heterogeneous support set by integrating data from two realistic but suboptimal scenarios: (1) labeled out-of-distribution support sets, which suffer from severe domain shifts, and (2) unlabeled in-distribution support sets, which contain test samples without ground-truth annotations. Under this paradigm, we investigate whether and how effectively combining these sources can overcome the limitations of relying on either source alone. Crucially, our analysis reveals fundamental alignments and contrasts between HC-ICL and traditional ICL mechanisms. Building upon these insights, we propose Progressive Arbitration of Contextual Evidence (PACE), a novel framework explicitly designed to guide robust hybrid-context reasoning. Extensive experiments demonstrate that our method establishes a strong baseline for this challenging setting, paving the way for practical multimodal ICL in the wild.
