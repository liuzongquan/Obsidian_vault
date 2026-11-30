---
title: "STAGE-Med: A Multi-Agent Framework for Interactive Medical Diagnosis Based on Structured Action Spaces and Global Exploration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35332"
tags: ["STAGE-Med", "多Agent诊断", "MIMIC-IV"]
---

# STAGE-Med: A Multi-Agent Framework for Interactive Medical Diagnosis Based on Structured Action Spaces and Global Exploration

提出STAGE-Med，多Agent结构化动作空间与全局探索，MIMIC-IV诊断准确率相对提升27%。

[阅读原文](https://arxiv.org/abs/2611.35332)

## 内容

arXiv:2611.35332v1 Announce Type: cross
Abstract: Large language model-based multi-agent systems have demonstrated substantial potential for clinical diagnosis. However, existing approaches typically rely on predefined expert roles or group discussions. Such designs are prone to role misassignment, evidence bias, and premature diagnostic convergence. We believe that these limitations may stem from a lack of effective constraints on the diagnostic action space, which may lead agents to pursue exploratory directions that do not align with case requirements early in the diagnostic process and to propagate these initial biases into subsequent examination selection and diagnostic decision-making. To address this issue, we propose a training-free multi-agent framework that combines clinically structured action spaces with global exploration for general-purpose diagnosis. The framework comprises a diagnostic council consisting of three agents, each of which acts solely within its own action subspace whilst sharing observations and intermediate differential diagnoses with the other agents. To mitigate the risk of local optima introduced by structural constraints, an independent global agent is granted access to the complete action space and is tasked with exploring cross-modal or previously overlooked diagnostic pathways. We evaluate the proposed framework on real-world clinical cases constructed from MIMIC-IV. The results demonstrate that our approach achieves an average relative improvement of 27\% in overall diagnostic accuracy compared with state-of-the-art single-agent and multi-agent methods based on multidisciplinary consultation, group discussion, and additional exploration steps. These findings demonstrate that combining clinically structured action-space constraints with global exploration provides a more effective and efficient multi-agent coordination mechanism for general-purpose clinical diagnosis.
