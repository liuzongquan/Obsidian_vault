---
title: "Prompt Stability Matters: Evaluating and Optimizing Auto-Generated Prompt in General-Purpose Systems"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2505.13546"
tags: ["提示稳定性", "多智能体", "语义稳定性"]
---

# Prompt Stability Matters: Evaluating and Optimizing Auto-Generated Prompt in General-Purpose Systems

提出语义稳定性指标与稳定性感知的通用提示生成系统，利用稳定性反馈迭代改进提示质量与系统级性能，提升准确率与输出一致性。

[阅读原文](https://arxiv.org/abs/2505.13546)

## 内容

arXiv:2505.13546v2 Announce Type: replace-cross
Abstract: Automatic prompt generation plays a crucial role in enabling general-purpose multi-agent systems to perform diverse tasks autonomously. Existing methods typically evaluate prompts based on their immediate task performance, overlooking the intrinsic qualities that determine their reliability. This outcome-centric view not only limits interpretability but also fails to account for the inherent stochasticity of large language models (LLMs). In this work, we bring attention to prompt stability-the consistency of model responses across repeated executions-as a key factor for building robust and effective prompt generation systems. To quantify this, we propose semantic stability as a criterion for assessing the response consistency of prompts. Based on the proposed metric, we developed the first stability-aware general-purpose prompt generation system that leverages stability feedback to iteratively enhance both prompt quality and system-level performance. Furthermore, we establish a logical chain between prompt stability and task success by analyzing the structural dependencies within our system, proving stability as a necessary condition for effective system-level execution. Empirical results across general and domain-specific tasks demonstrate that our stability-aware framework improves both accuracy and output consistency. By shifting the focus from one-off results to persistent reliability, our work offers a new perspective on prompt design and contributes practical tools for building more trustworthy general-purpose systems. The UI and source code for our system are publicly available at: https://xucheng63.github.io/MyDataPilot/.
