---
title: "Help Is Not Always a Cost: Difficulty-Aware RL for Efficient Hybrid Intelligence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01473"
tags: ["难度感知RL", "端云协作", "专家委派"]
---

# Help Is Not Always a Cost: Difficulty-Aware RL for Efficient Hybrid Intelligence

提出难度感知奖励的GRPO，训练本地模型自判断何时调用云端专家；在准确率与专家调用间取得更优平衡并迁移到多轮助手。

[阅读原文](https://arxiv.org/abs/2612.01473)

## 内容

arXiv:2612.01473v1 Announce Type: new
Abstract: Recent advances in local computing hardware and small language models (SLMs) are making it increasingly practical to run capable language agents directly on personal devices. As these local models become strong enough to solve an increasing fraction of complex tasks, an appealing paradigm is to handle most computation locally while selectively delegating only the most difficult cases to a more capable cloud model. However, realizing this paradigm requires the local model to recognize its own capability boundary: it must determine when it can solve a task itself and when external assistance is necessary. Existing methods that train such behavior treat every expert call as a cost, which can only lower the reward, even on problems the local model cannot solve alone. We argue that help is not always a cost. In this work, we train a self-orchestrating local model using reinforcement learning alone. The orchestrator can invoke a cloud expert as a tool at any point during its reasoning, incorporate the expert's response, and continue to produce the final answer. We extend GRPO with difficulty-aware reward shaping, which penalizes expert calls on problems the orchestrator can already solve and rewards them on problems it can not, with difficulty estimated online from its own no-expert solve rate. We further introduce Random and Oracle bounds to characterize expected accuracy as a function of delegation rate. Compared with heuristic rewards and prior delegation methods, our orchestrator achieves the best balance between accuracy and expert usage, and its expert calls follow problem difficulty closely. Despite being trained only on single-turn reasoning tasks, the learned delegation behavior transfers to the multi-turn personal-assistant benchmark Claw-Eval, where the orchestrator exceeds the Oracle bound while using only a small part of the expert's tokens. We will soon release the code.
