---
title: "Verify--Backtrack Loop: Structured Precondition Recovery for Long-Horizon Language Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41564"
tags: ["VBL", "长程智能体", "目标栈回溯"]
---

# Verify--Backtrack Loop: Structured Precondition Recovery for Long-Horizon Language Agents

提出免训练的Verify-Backtrack Loop维护目标栈并做双视野验证，AppWorld任务成功率较ReAct最高提升22.07个百分点。

[阅读原文](https://arxiv.org/abs/2610.41564)

## 内容

arXiv:2610.41564v1 Announce Type: new
Abstract: Language agents increasingly tackle long-horizon tasks in interactive environments, where actions often depend on latent preconditions. The core difficulty is not trajectory length but recovery: when a prerequisite is missing or an earlier decomposition fails, trying another plausible action rarely helps. ReAct and later reflection or adaptive-planning methods support local correction, but express recovery as free-form text, with no explicit control state linking the terminal goal, the active goal, and the failure source. We introduce the Verify--Backtrack Loop (VBL), a training-free extension of ReAct that turns precondition discovery and failure diagnosis into structured planning-state updates. VBL maintains the task decomposition as a bounded goal stack and, on goal activation, execution failure, or material state change, jointly verifies two horizons---whether the active goal contributes to the terminal goal and whether it is feasible in the current state. These dual-horizon judgments, combined with typed failure attribution, trigger explicit operations---Push, Pop, retry, or BacktrackTo the parent. We evaluate VBL with Qwen3.5-9B, GPT-4o, and DeepSeek-V3.2 on AppWorld, ALFWorld, and ScienceWorld. VBL improves over ReAct and reflection-based control on every backbone--benchmark pair. On the challenging AppWorld setting, it improves task success by up to 22.07 percentage points over ReAct. Ablations show that removing either verification or diagnosis degrades performance, in several settings below ReAct, confirming that the two mechanisms are complementary. These results show that reliable long-horizon interaction benefits from revising the planning state, not merely the next action.
