---
title: "TaReD: Tool-Aware Recursive Decomposition for Long-Horizon Tasks"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 81
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11268"
tags: ["TaReD", "工具递归分解", "长时程任务"]
---

# TaReD: Tool-Aware Recursive Decomposition for Long-Horizon Tasks

提出工具感知递归分解TaReD，按能力层级组织工具并递归拆解任务，成功率最高提升40个百分点。

[阅读原文](https://arxiv.org/abs/2610.11268)

## 内容

arXiv:2610.11268v1 Announce Type: new
Abstract: Agents combine reasoning with tools to interact with external systems and complete real-world tasks. Early agents typically interleave reasoning and actions along a single execution chain. On complex tasks, this chain becomes unreliable because growing histories obscure intermediate dependencies and allow early planning errors to propagate. Recursively decomposing a complex task into smaller subtasks offers a natural solution, yet effective decomposition must account for the system's capabilities so that each subtask can be executed by the available tools. In realistic systems, however, tool libraries can be too large to expose in full. Injecting every tool description consumes substantial context while making relevant tools harder to retrieve and useful task boundaries harder to identify. We propose tool-aware recursive decomposition, which organizes tools by functional relationships into a hierarchy of capabilities. During execution, the agent discovers tools on demand and uses the hierarchy to recursively decompose a complex task into a subtask tree whose levels are aligned with the capabilities required at each stage. Experiments on complex real-world tasks show that the proposed method improves end-to-end task success rate by up to 40 percentage points over the compared baselines. The implementation of TaReD is available on GitHub: https://github.com/WeiXiang-Mao/TaReD.
