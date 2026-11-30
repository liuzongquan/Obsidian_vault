---
title: "Capturing Design Intent Before The Code"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35056"
tags: ["Sdlicit", "多智能体", "软件设计"]
---

# Capturing Design Intent Before The Code

提出知识接地的多智能体框架Sdlicit，经MCP集成VS Code，将客户简报转为SOW、需求规格、架构决策与Gherkin场景。

[阅读原文](https://arxiv.org/abs/2611.35056)

## 内容

arXiv:2611.35056v1 Announce Type: cross
Abstract: Generative AI is transforming software development, but its impact on early stage engineering practices remains limited. This contributes to a growing disconnect between architectural intent and implementation. To this end, this research introduces Sdlicit as a knowledge-grounded multi-agent framework designed to enforce traceability across software engineering artifacts throughout the design phase. Integrated with Visual Studio Code and exposed through the Model Context Protocol (MCP), the system supports the transformation of unstructured client briefs into structured Statements of Work, Software Requirements Specifications, architecture decisions, and parser valid Gherkin scenarios. The evaluation shows that LightRAG-based grounding over engineering standards achieves high retrieval reliability, yielding a RAGAS faithfulness score of 0.974. Moreover, by maintaining artifact relationships by construction, Sdlicit produces dependency networks 5.4 times denser than conventional workflows (85.6 versus 15.8 links). Additionally, replay comparison of generated architectural decision records based on an input brief showed a fair amount of matching against ground-truth values; as assessed by a LLM-as-a-judge based evaluation. These findings reflect that knowledge-grounded and traceability-centric AI systems have the potential to strengthen pre-implementation software engineering processes and mitigate documentation drift.
