---
title: "InteractAgent: Agentic Human Motion Interaction with Memory-Augmented Reflection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25649"
tags: ["InteractAgent", "MLLM", "人-场景交互"]
---

# InteractAgent: Agentic Human Motion Interaction with Memory-Augmented Reflection

InteractAgent用单一MLLM充当规划者与评估者，闭环规划-执行-反思实现长程人场景交互。

[阅读原文](https://arxiv.org/abs/2610.25649)

## 内容

arXiv:2610.25649v1 Announce Type: cross
Abstract: Long-horizon human-scene interaction requires coordinated spatial reasoning, physical feasibility, and the ability to recover from compounding execution errors. Text-driven motion models are largely scene-agnostic and lack closed-loop correction, while geometry-conditioned approaches depend on paired scene-motion training or explicit 3D preprocessing that limits generalization to novel layouts and open-vocabulary goals. We present InteractAgent, an agentic multimodal LLM system for long-horizon human-scene interaction that plans, executes, observes, and reflects in a closed loop, using a single MLLM as both planner and evaluator and a frozen MotionLLM as the executor. InteractAgent integrates Online Observation for step-wise recovery decisions (continue/redo/replan) and Memory-Augmented Reflection for multi-round plan refinement with adaptive stopping. On UniHSI, InteractAgent improves task success and reduces penetration compared with training-free baselines. Code: https://github.com/AIGeeksGroup/InteractAgent.
