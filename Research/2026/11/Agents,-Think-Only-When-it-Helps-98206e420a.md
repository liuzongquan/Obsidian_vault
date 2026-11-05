---
title: "Agents, Think Only When it Helps"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05709"
tags: ["智能体蒸馏", "思维监督", "动作监督"]
---

# Agents, Think Only When it Helps

论文解耦教师轨迹中的思维与动作监督，发现思维监督对智能体动作性能影响很小。

[阅读原文](https://arxiv.org/abs/2611.05709)

## 内容

arXiv:2611.05709v1 Announce Type: new
Abstract: LLM agent distillation transfers agentic capabilities to student models by training on complete teacher trajectories that typically interleave thoughts and actions. We question how critical thought supervision is for agents' ultimate action performance. To answer this, we disentangle their impacts by independently perturbing teacher thoughts and actions during distillation. On widely adopted agent benchmarks across model scales, altering or discarding thoughts has little effect on student performance. We find, however, that thought supervision becomes important when information about the thought is not disclosed in the corresponding action during training. By identifying such discrepant cases, our findings challenge the common practice of distilling entire teacher trajectories for LLM agents, and offer a new insight that thought supervision can be a discernible choice for efficiency depending on whether the information of thought is disclosed in the action.
