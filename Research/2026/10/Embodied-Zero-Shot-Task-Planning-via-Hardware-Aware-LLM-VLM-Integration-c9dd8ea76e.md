---
title: "Embodied Zero-Shot Task Planning via Hardware-Aware LLM-VLM Integration for Grounded Robotic Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14106"
tags: ["LLM-VLM规划", "Franka", "Isaac Sim"]
---

# Embodied Zero-Shot Task Planning via Hardware-Aware LLM-VLM Integration for Grounded Robotic Manipulation

提出硬件感知的LLM-VLM操作框架，LLM仅生成符号任务信息、VLM校验模糊对象，坐标与抓取由确定性模块处理，在Isaac Sim中完成抓取、避障与顺序操作仿真试验。

[阅读原文](https://arxiv.org/abs/2610.14106)

## 内容

arXiv:2610.14106v1 Announce Type: cross
Abstract: Large language models can translate natural-language instructions into plausible manipulation plans, but robotic execution requires physically grounded decisions that respect robot embodiment, workspace geometry, reachability, collision constraints, and grasp feasibility. This paper presents a hardware-aware large language model-vision-language model (LLM-VLM) manipulation framework for a simulated Franka Research 3 robot in NVIDIA Isaac Sim. The framework separates symbolic reasoning from metric execution: an API-hosted LLM planner receives a structured scene summary and generates only symbolic task information, including the object to manipulate, target relation, approach preference, and objects to avoid. A local Qwen3-VL 8B VLM verifier supports semantic confirmation of ambiguous objects and open-container surrogates. Both the LLM planner and the VLM verifier are prohibited from generating robot coordinates, grasp poses, keepout dimensions, gripper commands, trajectory waypoints, or success labels. Instead, these decisions are handled by deterministic grounding and execution modules that use the robot model, scene geometry, MoveIt 2 collision checking, inverse kinematics, grasp validation, release verification, and final visual assessment. Execution feedback is returned only as symbolic context for replanning. The framework is evaluated through simulated digital-twin trials involving pickup, occluded-source access, keepout reasoning, relation placement, and sequential manipulation tasks.
