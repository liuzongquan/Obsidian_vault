---
title: "Fine-MFA: Towards Fine-grained Failure Attribution for Multimodal Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35768"
tags: ["Fine-MFA", "失败归因", "多模态Agent"]
---

# Fine-MFA: Towards Fine-grained Failure Attribution for Multimodal Agents

论文提出Fine-MFA细粒度多模态失败归因框架，加入多模态证据接地与跨模态错误传播推理，并评估归因对下游恢复的价值。

[阅读原文](https://arxiv.org/abs/2611.35768)

## 内容

arXiv:2611.35768v1 Announce Type: new
Abstract: Understanding why multimodal agents fail is essential for improving their reliability in complex interactive environments. However, existing failure attribution studies largely focus on locating and classifying errors, overlooking the multimodal evidence underlying failures and how errors propagate through subsequent interactions. This limits the verifiability of failure diagnoses and leaves their utility for downstream recovery unclear. To bridge these gaps, we introduce Fine-MFA, a unified evaluation framework for fine-grained multimodal failure attribution. Fine-MFA extends conventional error diagnoses with multimodal evidence grounding and cross-modal error propagation reasoning, supported by annotated real-world failure trajectories from GUI and embodied environments. Through systematic evaluations, we reveal that current agents struggle with fine-grained attribution, particularly in reconstructing error propagation, despite their ability to generate plausible, evidence-supported explanations. We further demonstrate the importance of visual evidence in accurately diagnosing cross-modal failures. Beyond attribution accuracy, we investigate whether fine-grained diagnoses facilitate downstream recovery. Our results reveal greater recovery benefits for cross-modal failures, with multimodal evidence providing particularly valuable guidance. Further analysis shows that these benefits depend on how agents utilize different diagnostic components, highlighting the need for adaptive attribution utilization. Together, our findings establish a comprehensive perspective on multimodal failure attribution, connecting diagnostic accuracy with practical recovery utility.
