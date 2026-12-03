---
title: "PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03735"
tags: ["PhiLiveBench", "地球观测", "MCP"]
---

# PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation

PhiLiveBench用261个任务与MCP生态评测地球观测Agent，最佳模型仅得0.856分（满分2分）。

[阅读原文](https://arxiv.org/abs/2612.03735)

## 内容

arXiv:2612.03735v1 Announce Type: new
Abstract: Earth Observation (EO) workflows require agents to retrieve heterogeneous data, coordinate specialised tools, execute multi-step analyses, and interpret scientific outputs. Yet existing benchmarks often rely on static environments or evaluate execution trajectories and final answers separately, limiting their ability to assess the reliability of agents operating on real-world EO resources. We introduce PhiLiveBench, a benchmark of 261 human-validated tasks supported by a Model Context Protocol (MCP) ecosystem enabling single- and multi-agent execution across live, snapshot-dependent, and fixed information sources. PhiLiveBench assigns outcome evaluations by answer type, combining deterministic and numerical verification, rubric-based assessment of open-ended answers, and agent-as-a-judge inspection of generated artifacts, while tool and agent execution trajectories are scored separately. Across 12 model configurations, the best-performing model, DeepSeek-V4-Flash-Vision-Exp, achieves an overall score of only 0.856 on a 0--2 scale. Results reveal persistent difficulties in cross-agent synthesis and producing verifiable scientific outputs. Moreover, EO-specialised LLMs do not consistently improve performance, the benefits of multi-agent delegation depend on the underlying model, and following the expected sequence of tool calls does not necessarily lead to better answers. These findings highlight the need to assess both procedural competence and scientific validity when benchmarking agentic EO systems.
