---
title: "Sparse Reward Subsystem in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.00986"
tags: ["稀疏奖励子系统", "value神经元", "PRM"]
---

# Sparse Reward Subsystem in Large Language Models

论文发现LLM隐藏状态奖励信息集中于稀疏神经元，可预测置信度并用于推理搜索。

[阅读原文](https://arxiv.org/abs/2602.00986)

## 内容

arXiv:2602.00986v3 Announce Type: replace
Abstract: Recent studies show that LLM hidden states encode reward-related information, such as answer correctness and model confidence. However, existing approaches typically fit black-box probes on the full hidden states, offering little insight into how this information is structured across neurons. In this paper, we show that reward-related information is concentrated in a sparse subset of neurons. Using simple probing, we identify two types of neurons: value neurons, whose activations predict state value, and dopamine neurons, whose activations encode step-level temporal difference (TD) errors. Together, these neurons form a sparse reward subsystem within LLM hidden states. These names are drawn by analogy with neuroscience, where value neurons and dopamine neurons in the biological reward subsystem also encode value and reward prediction errors, respectively. We demonstrate that value neurons are robust and transferable across diverse datasets and models, and provide causal evidence that they encode reward-related information. Finally, we show applications of the reward subsystem: value neurons serve as effective predictors of model confidence, and dopamine neurons can function as a process reward model (PRM) to guide inference-time search. Our code is available at https://github.com/zou-group/reward\_subsystem.
