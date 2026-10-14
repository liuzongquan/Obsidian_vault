---
title: "HarnessMDP: Learning to Control LLM Agent Harnesses with Offline Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.05458"
tags: ["HarnessMDP", "智能体执行", "离线RL"]
---

# HarnessMDP: Learning to Control LLM Agent Harnesses with Offline Reinforcement Learning

提出HarnessMDP，将智能体执行编排建模为有限时域MDP，离线学习harness策略并在线控制新执行。

[阅读原文](https://arxiv.org/abs/2607.05458)

## 内容

arXiv:2607.05458v2 Announce Type: replace-cross
Abstract: The execution harness is a critical component of LLM agents, shaping how the agent interacts with its environment and organizes multi-step execution. Prior work has shown that improving tools, workflows, and other harness components can substantially improve agent performance. This suggests that the harness can be treated as a learnable control layer that adapts execution decisions from experience, rather than as a predetermined execution configuration. In this work, we introduce HarnessMDP, a learning-based framework that makes harness control itself learnable. HarnessMDP formulates agent execution as a finite-horizon Markov decision process, where the harness learns to select structural execution actions from the evolving agent state. The harness policy is learned offline from collected trajectories using task performance and deployed online to adaptively control new executions. Extensive experiments on coding tasks, tau-bench, AgentBench, and other agent evaluation settings show that HarnessMDP consistently improves execution behavior and final task performance over baseline harnesses. These results demonstrate the effectiveness of HarnessMDP and establish learnable harness control as a practical mechanism for improving LLM agents through better execution.
