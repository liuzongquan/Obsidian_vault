---
title: "More with Less: Efficient Parallel Scientific Code Translation via an Agent-Skill Workflow"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08947"
tags: ["Agent-Skill", "代码翻译", "CUDA"]
---

# More with Less: Efficient Parallel Scientific Code Translation via an Agent-Skill Workflow

提出智能体技能框架分离翻译、编译诊断与执行验证，30个HeCBench内核双向翻译中18种组合正确率均提高且token最多省52.4%。

[阅读原文](https://arxiv.org/abs/2611.08947)

## 内容

arXiv:2611.08947v1 Announce Type: cross
Abstract: Translating parallel scientific codes between HPC programming frameworks is a critical but labor-intensive task. Existing LLM-based approaches rely on fixed sequential pipelines with undifferentiated repair strategies and correctness criteria that do not match scientific computing practice. We present an agent-skill framework that separates translation, compilation diagnosis, and execution validation into three autonomous agents coordinated by a verdict-driven orchestrator, routing each failure to a targeted repair skill rather than retrying blindly. An automated output check drives the self-correction loop, complemented by an offline LLM-based verification that exposes false positives escaping compiler and runtime checks. We evaluate the framework on 30 HeCBench kernels translated bidirectionally among CUDA, OpenMP, and SYCL with three open-source LLMs. Our framework attains the higher verified correctness rate in all 18 model and direction combinations over a state-of-the-art baseline while consuming up to 52.4% fewer tokens, remaining consistent across models and directions without architectural modification.
