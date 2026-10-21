---
title: "Backend-Frontend Converter: Component-Based Conversion of .NET Computational Models to TypeScript"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 62
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24492"
tags: [".NET转TypeScript", "组件化转换", "数值验证"]
---

# Backend-Frontend Converter: Component-Based Conversion of .NET Computational Models to TypeScript

论文提出把 .NET 组件化计算模型转换为 TypeScript 的架构，在四个轨道场景与交易策略对比中保持输出一致。

[阅读原文](https://arxiv.org/abs/2610.24492)

## 内容

arXiv:2610.24492v1 Announce Type: new
Abstract: Computational models developed in .NET often need to run locally within web applications. We present Backend--Frontend Converter, an architecture for generating TypeScript implementations of component-based models. The converter maps components, connections, aliases, and formula trees to model-specific TypeScript code. Reusable runtime libraries provide numerical integration, data access, and state handling. We evaluate stored generated implementations through four orbital scenarios and a recorded trading-strategy comparison. Orbital calculations execute in a browser and are paired with C\# results by crossing event and timestamp; trading outputs are aligned by date. Analytic scheduler tests and deliberately perturbed outputs assess the validation procedure. Each orbital scenario produces 91 paired events with identical timestamps. Position and velocity differences remain below $(10^{-6}\)~km$ and $(10^{-9}\)~km/s$. All 20 analytic scheduler checks pass, and the comparator detects each of three prescribed state and time perturbations. The trading comparison contains 501 aligned daily records with matching indicator values, positions, and order events. The evaluated implementations preserve the compared outputs across the C#/TypeScript boundary. Component-specific generation and reusable execution libraries provide a practical route from supported .NET computational models to TypeScript applications.
