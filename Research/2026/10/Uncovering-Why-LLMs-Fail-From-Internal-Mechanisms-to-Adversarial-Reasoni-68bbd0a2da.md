---
title: "Uncovering Why LLMs Fail: From Internal Mechanisms to Adversarial Reasoning Trajectories"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37369"
tags: ["CauTrace", "LLM失败诊断", "推理轨迹"]
---

# Uncovering Why LLMs Fail: From Internal Mechanisms to Adversarial Reasoning Trajectories

提出CauTrace白盒框架，从功能状态、表示传播与轨迹诊断LLM失败。

[阅读原文](https://arxiv.org/abs/2610.37369)

## 内容

arXiv:2610.37369v2 Announce Type: replace
Abstract: Large language models (LLMs) are usually evaluated by final-output correctness or safety, yet an endpoint label does not reveal how a failure develops throughout the reasoning process. We therefore ask whether ordinary reasoning failures and adversarially induced failures can be characterized using the same internal coordinates. Towards this end, we in this paper study a white-box diagnostic framework CauTrace to disclose the root-cause of why LLM fails from three fundamental inspections: Functional States, Propagation of Representation, Temporal-State Coordination and Reasoning Trajectory. First, seven functional states are creatively defined to represent the support and constraint processing in LLMs. Second, the propagation of representation change measures how the changes among the seven states persist across subsequent Transformer blocks. Third, temporal-state coordination and trajectory topology characterize when the commitment and verification occur relative to the support, and how the dominant state sequence evolves over the full inference process. Finally, we evaluate CauTrace on both clean reasoning failures and paired adversarial perturbations. Across Qwen and LLaMA-family models, the failed traces show weaker Attention-MLP agreement on support-state updates and less verification activity relative to commitment, while the exact representation-level signatures and timing shifts vary by architecture. Held-out repair and steering tests demonstrate consistent operational signals that were in line with our claims for certain models and specific settings, with aligned steering producing the predicted directional changes in process measures. Overall, CauTrace provides a unified diagnostic framework for analyzing failure dynamics through changes in support, commitment, and verification, which would shed light on the in-depth research on LLM security.
