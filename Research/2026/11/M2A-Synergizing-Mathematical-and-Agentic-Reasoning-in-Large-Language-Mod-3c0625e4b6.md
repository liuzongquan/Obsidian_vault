---
title: "M2A: Synergizing Mathematical and Agentic Reasoning in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09879"
tags: ["M2A", "模型合并", "SWE-Bench"]
---

# M2A: Synergizing Mathematical and Agentic Reasoning in Large Language Models

提出M2A通过参数空间模型合并协同数学与智能体推理，将Qwen3-8B的SWE-Bench Verified解决率从44.0%提至51.2%。

[阅读原文](https://arxiv.org/abs/2605.09879)

## 内容

arXiv:2605.09879v2 Announce Type: replace
Abstract: While reasoning has become a central capability of large language models (LLMs), the reasoning patterns required for different scenarios are often misaligned. Mathematical reasoning typically relies on intrinsic logic to solve closed-world problems in a single response, whereas agentic reasoning requires not only internal reasoning but also multi-turn interaction with external environments, interleaving thought and action. This misalignment prevents mathematical and agentic reasoning from effectively benefiting from each other, often yielding unstable reasoning behavior and only limited performance gains under multi-task learning. In this paper, we propose M2A, a novel paradigm that synergizes mathematical and agentic reasoning via model merging. To avoid overfitting to superficial reasoning patterns under joint training, M2A operates directly in parameter space: it identifies the feature subspace critical for agent behavior, and merges the mathematical reasoning task vector only along its null space, thereby injecting reasoning capability along directions that do not perturb agent behavior. Unlike SFT or RL, M2A requires no additional gradient-update and exposes the merging coefficient as a simple knob for controlling reasoning length. Experiments in a challenging real-world coding agent setting show that our method effectively extends agentic reasoning depth and delivers substantial performance improvements. Applied to a fine-tuned Qwen3-8B, M2A improves its SWE-Bench Verified resolved rate from 44.0% to 51.2% without retraining the model. Further experiments demonstrate that M2A generalizes across model families, agent scaffolds, and task domains.
