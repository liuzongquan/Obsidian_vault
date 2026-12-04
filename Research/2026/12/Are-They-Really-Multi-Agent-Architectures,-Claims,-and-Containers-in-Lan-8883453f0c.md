---
title: "Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05071"
tags: ["LangGraph", "多智能体", "实证研究"]
---

# Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems

实证分析443个LangGraph系统，发现67.3%实为固定工作流或单智能体，40.7%的架构声明夸大了智能体数量。

[阅读原文](https://arxiv.org/abs/2612.05071)

## 内容

arXiv:2612.05071v1 Announce Type: cross
Abstract: Large language model (LLM) agents are increasingly shaping software frameworks, benchmarks, and deployment platforms. However, the distinction between workflows and agents remains inconsistent, and little is known about how multi-agent systems are actually implemented, described, and deployed. In this paper, we conduct an empirical study of 443 open-source LangGraph systems that ship deployment artifacts. We examine their source-level architectures, compare implemented architectures with repository claims, and investigate how logical agents map to container deployments. Our findings reveal substantial gaps between claims and implementations. We find that 67.3% of systems are fixed workflows or single-agent applications, while 40.7% of systems making architectural claims overstate their agent multiplicity. Two-thirds of fixed-roster multi-agent systems hide agents beyond the outer graph, and only three systems assign an agent role its own container. Moreover, multi-agent systems are substantially more likely to execute model-generated code, often without isolation. These findings help researchers develop more representative benchmarks and datasets, practitioners assess agent architectures beyond advertised claims, and tool and platform developers design analysis and deployment solutions that better reflect real-world agentic systems.
