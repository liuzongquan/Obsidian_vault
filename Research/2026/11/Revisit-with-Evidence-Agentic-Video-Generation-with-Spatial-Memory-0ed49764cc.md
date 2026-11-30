---
title: "Revisit with Evidence: Agentic Video Generation with Spatial Memory"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37026"
tags: ["Revisit-with-Evidence", "空间记忆", "视频生成"]
---

# Revisit with Evidence: Agentic Video Generation with Spatial Memory

提出Revisit-with-Evidence智能体框架，协调视觉记忆与几何工具，提升相机可控视频生成的场景一致性。

[阅读原文](https://arxiv.org/abs/2611.37026)

## 内容

arXiv:2611.37026v1 Announce Type: new
Abstract: Camera-controlled video generation should preserve scenes across revisits despite incomplete historical evidence. We introduce Revisit-with-Evidence, an agentic framework that learns to coordinate visual Memory and Geometry tools around a frozen video backbone. An evidence-conditioned planner selects historical references, conditioning strengths, and tool calls using observation support and tool feedback. After imitation initialization, trajectory-level reinforcement learning on real generation rollouts optimizes video quality, task completion, and execution cost; checkpoints enable continued training from additional real interactions. Immutable observations remain distinct from scene estimates and generated hypotheses. A fixed verifier checks revisions against current and fixed initial references, returning feedback for replanning and rollback. Across 160 DL3DV development captures, the trained RL agent reduces LPIPS from 0.3403 to 0.3336 and improves the VBench six-dimension quality subscore by 2.84 points over Fixed-tool Top4 using the same conditioning modules.
