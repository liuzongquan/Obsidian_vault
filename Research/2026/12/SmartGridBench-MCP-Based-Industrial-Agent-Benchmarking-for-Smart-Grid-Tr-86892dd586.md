---
title: "SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00963"
tags: ["SmartGridBench", "MCP", "工业Agent"]
---

# SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations

提出SmartGridBench，用36个变压器运维场景对比MCP与直连编排，MCP增加延迟但无质量增益。

[阅读原文](https://arxiv.org/abs/2612.00963)

## 内容

arXiv:2612.00963v1 Announce Type: new
Abstract: Industrial LLM agents are increasingly evaluated as tool-using systems, but current benchmarks underrepresent maintenance workflows where decisions require coordinated reasoning across diverse operational interfaces. We present SmartGridBench, an AssetOpsBench extension for smart-grid power transformer operations. SmartGridBench pairs a license-clean synthetic transformer fleet with 36 validated transformer-maintenance scenarios and four tool domains: IoT telemetry, fault and maintenance standards, time-series forecasting, and work orders, exposed through both direct-call and Model Context Protocol (MCP) tool surfaces. The benchmark separates two often-confounded factors in industrial-agent evaluation: protocol transport overhead and orchestration strategy. In controlled A100 runs with Llama-3.1-8B-Instruct, we evaluate direct Agent-as-Tool, MCP Agent-as-Tool, optimized MCP transport, Plan-Execute, Verified Plan-Execute, Self-Ask, optimized-serving follow-ons, and mitigation ablations over repeated judged trials. The current evidence floor contains 2,420 judged trajectories across 37 row groups, including a 31-scenario core matrix and hosted-70B top-ups. The resulting matrix shows that MCP standardization adds measurable latency without a corresponding quality gain, that PE-family orchestration raises judged quality at higher latency, and that Self-Ask and optimized transport are not uniformly positive. A mitigation ladder over evidence guard, repair, and fault-risk adjudication makes failure accounting more auditable: repair is the narrowest positive intervention, while guard and adjudication often expose quality-completion trade-offs rather than improving pass rate. SmartGridBench contributes a reusable industrial benchmark resource and an auditable systems study of protocol and orchestration choices in tool-using agents.
