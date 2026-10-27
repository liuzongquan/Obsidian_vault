---
title: "Asking the World: Generalist Physical Reasoning through Agentic World Modeling and Probing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.39135"
tags: ["Asking the World", "世界模型探测", "物理推理"]
---

# Asking the World: Generalist Physical Reasoning through Agentic World Modeling and Probing

ATW智能体先由视频建模可执行世界再探测干预，CLEVRER达80.82%，比直接使用Gemini-3-Flash高46.5个点。

[阅读原文](https://arxiv.org/abs/2609.39135)

## 内容

arXiv:2609.39135v2 Announce Type: replace
Abstract: Physical reasoning from video requires inferring latent physical properties and dynamics beyond direct observation. Direct VLM inference remains unreliable on complex physical tasks without explicit modeling and validation, while predefined tool pipelines rely on task- and domain-specific priors that limit generalization across materials, dynamics, and reasoning tasks. We introduce Asking the World (ATW), a generalist agent that constructs and interrogates task-relevant executable worlds through two adaptive stages: World Modeling calibrates a world from video, while World Probing queries, simulates, and intervenes on it to obtain question-relevant evidence. Rather than prescribing the operations in either stage, ATW determines how to model and probe according to the scene and question. We develop PolyWorld Engine, a lightweight and highly programmable Warp-based multiphysics simulator for constructing and probing worlds with rigid bodies, soft bodies, cloth, ropes, fluids, and their coupled interactions. CEM-based system identification recovers task-relevant dynamics during World Modeling. The resulting world becomes an active workspace for question-directed physical experiments rather than a predetermined downstream tool. We evaluate ATW on CLEVRER, ContPhy, and three real-world scenarios. Using Gemini-3-Flash as its base VLM, ATW achieves 80.82% overall per-question accuracy on CLEVRER, improving direct Gemini-3-Flash by 46.50 points, GPT-5.5 by 13.58 points, and PhysMind by 8.27 points. On ContPhy, it reaches 70.56% overall accuracy, surpassing Gemini-3-Flash by 28.10 points and GPT-5.5 by 3.53 points. Across the three real-world scenarios, ATW achieves 71.67% accuracy, 28.33 points above GPT-5.5. These results establish agentic world modeling and probing as an effective, execution-grounded approach to generalist physical reasoning. Project page: https://asking-the-world.github.io/
