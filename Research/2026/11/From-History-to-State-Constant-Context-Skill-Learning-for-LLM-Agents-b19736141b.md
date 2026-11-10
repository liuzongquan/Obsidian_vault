---
title: "From History to State: Constant-Context Skill Learning for LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.05413"
tags: ["常数上下文", "技能学习", "89.6%成功率"]
---

# From History to State: Constant-Context Skill Learning for LLM Agents

提出常数上下文技能学习，把可复用流程写入轻量任务模块，ALFWorld未见任务成功率89.6%，每轮提示token减少2至7倍。

[阅读原文](https://arxiv.org/abs/2605.05413)

## 内容

arXiv:2605.05413v2 Announce Type: replace
Abstract: Large language model (LLM) agents are increasingly used to operate browsers, files, code and tools, making personal assistants a natural deployment target. Yet personal agents face a privacy-cost-capability tension: cloud models execute multi-step workflows well but expose sensitive intermediate context to external APIs, while local models preserve privacy but remain less reliable. Both settings also pay repeatedly for long skill prompts and growing histories. We propose constant-context skill learning, a context-to-weights framework for recurring agent workflows: reusable procedures are learned in lightweight task-family modules, while inference conditions only on the current observation and a compact state block. A deterministic tracker renders this state block from task progress and supplies aligned subgoal rewards, so each module can be trained with step-level SFT and refined through online RL. Across ALFWorld, WebShop, and SciWorld, our agents achieve strong performance across Qwen3-4B, Qwen3-8B, Qwen3-14B, and Llama-3.1-8B. With Qwen3-8B, SFT+RL reaches 89.6% unseen success on ALFWorld, 76.8% success on WebShop, and 66.4% unseen success on SciWorld. They match or exceed strong published agent-training results while reducing prompt tokens per turn by 2-7x relative to controlled ReAct prompting baselines, showing that procedural context can be moved from prompts into weights. Code is available at https://github.com/haoyangxie/constant-context-skill-learning.
