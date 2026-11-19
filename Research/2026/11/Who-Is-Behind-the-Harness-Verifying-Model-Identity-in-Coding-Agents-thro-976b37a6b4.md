---
title: "Who Is Behind the Harness? Verifying Model Identity in Coding Agents through Behavioral Fingerprinting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.28559"
tags: ["LIDAR", "模型指纹", "编码Agent"]
---

# Who Is Behind the Harness? Verifying Model Identity in Coding Agents through Behavioral Fingerprinting

提出LIDAR主动黑盒指纹方法，通过三个编码探针与执行轨迹识别Agent背后模型，闭集Top-1准确率91.39%-98.89%。

[阅读原文](https://arxiv.org/abs/2609.28559)

## 内容

arXiv:2609.28559v2 Announce Type: replace-cross
Abstract: LLMs increasingly operate through coding-agent harnesses that inspect repositories, invoke tools, and modify files. Substituting the model behind such an agent can therefore change security-relevant decisions, including whether it verifies changes or recovers safely from failures. Existing LLM fingerprints largely infer identity from direct text or token distributions. In coding agents, these signals are mediated by system instructions, controller logic, tools, and execution feedback, limiting their transfer.
We present LIDAR (LLM Identification from Decisions and Actions at Runtime), an active black-box fingerprinting method for coding-agent execution. Three coding probe pairs expose post-edit verification, transient-failure recovery, and specification--test conflict resolution under controlled changes. LIDAR represents the resulting trajectories with complementary instance-level and distribution-level features and compares them with clean references using a lightweight probabilistic identifier. It requires no access to model weights, logits, or provider internals.
We evaluate 24 models from eight families on OpenCode, OpenHands, and mini-swe-agent, fitting separate references for each harness. Closed-set Top-1 accuracy ranges from 91.39\% to 98.89\% across the three harnesses, exceeding all three baselines in each setting. When the audit also includes unregistered models from the same families, balanced accuracy ranges from 79.58\% to 80.42\%. These results show that agent execution behavior provides model-identity evidence beyond final outputs.
