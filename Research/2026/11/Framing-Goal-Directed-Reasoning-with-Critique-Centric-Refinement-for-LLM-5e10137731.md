---
title: "Framing Goal-Directed Reasoning with Critique-Centric Refinement for LLM-Symbolic Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36164"
tags: ["LLM-GRCR", "符号规划", "批评式精炼"]
---

# Framing Goal-Directed Reasoning with Critique-Centric Refinement for LLM-Symbolic Planning

论文提出LLM-GRCR，用统一动作语义与因果依赖表示支撑目标导向规划生成和以批评为中心的精炼，八个规划域平均解题率最高。

[阅读原文](https://arxiv.org/abs/2611.36164)

## 内容

arXiv:2611.36164v1 Announce Type: new
Abstract: Planning has been a central field in AI and agent research. Despite recent advances in large language model (LLM) reasoning, accurate planning remains challenging as it requires LLMs to reason over long-horizon action sequence and coordinate multi-step decision toward goal attainment. Symbolic planning, with its explicitly represented action semantics and precisely generated plans, provides a well-structured schema for promoting the planning capabilities of LLMs, represented by LLM-symbolic planning. However, existing LLM-symbolic planning approaches typically rely on direct action-sequence generation or free-form reasoning, without explicit mechanisms to frame the representation and causal dependencies underlying plan construction and revision, potentially leading to planning failures. To improve the planning capabilities of LLMs, in this paper, we propose LLM-GRCR, a structured framework that formulates LLM-symbolic planning as two complementary components: goal-directed plan generation and critique-centric plan refinement, both grounded on a shared structured representation of action semantics, causal dependencies and conflicts. Specifically, goal-directed plan generation utilizes structured representation of causal dependencies to facilitate CoT-like LLM reasoning for reliable plan construction. Critique-centric plan refinement then identifies causal threats and ordering constraints (i.e. critiques) as structured representation to support agentic LLM self-improve. Experiments across eight standard planning domains show that LLM-GRCR achieves the highest average problem-solving rate among the representative baselines, demonstrating the effectiveness of our neuro-symbolic framework with explicitly framing of plan generation and refinement.
