---
title: "Reliability by Architecture: Agentic Workflows for Validated Multi-Physics Simulation from Natural Language"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23473"
tags: ["多物理仿真", "智能体工作流", "GEOS"]
---

# Reliability by Architecture: Agentic Workflows for Validated Multi-Physics Simulation from Natural Language

提出LLM智能体与确定性例程协作的多物理仿真工作流，在CO2封存问题中提升输入有效性与可验证性。

[阅读原文](https://arxiv.org/abs/2611.23473)

## 内容

arXiv:2611.23473v1 Announce Type: cross
Abstract: Preparing, executing, and validating strongly coupled multi-physics simulations require expert time. Agentic workflows use large language models (LLMs) to coordinate them from natural-language descriptions, but reliability requires checks of physical consistency and fidelity to the problem description. Our agentic harness implements explicit task allocation: LLMs interpret user requests and simulator diagnostics, generate input components not covered by predefined construction rules, and propose repairs, while deterministic routines construct supported components and check inputs, edits, and results. We evaluate CO2-storage problems using the multi-physics simulator GEOS, from compositional flow to flow-poromechanics with frictional fault contact. In 80 attempts on two flow problems, grounding raises the proportion of structurally valid inputs from 5/20 to 20/20, but acceptance reaches 20/20 only with complete rule-based input preparation. With identical inputs, local repairs correct three seeded defects while preserving valid inputs. Supporting tests identify simulations passing physics checks despite differing from the problem description or reference results.
