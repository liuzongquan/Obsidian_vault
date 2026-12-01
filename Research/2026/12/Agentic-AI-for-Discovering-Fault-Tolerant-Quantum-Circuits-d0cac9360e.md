---
title: "Agentic AI for Discovering Fault-Tolerant Quantum Circuits"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18504"
tags: ["量子纠错", "容错电路", "程序合成"]
---

# Agentic AI for Discovering Fault-Tolerant Quantum Circuits

将容错Clifford电路设计表述为智能体进化式程序合成，LLM自主运行代码并由穷举验证器校验容错性。

[阅读原文](https://arxiv.org/abs/2611.18504)

## 内容

arXiv:2611.18504v2 Announce Type: replace-cross
Abstract: Scaling quantum computing toward practical quantum advantage depends critically on the efficiency of circuits that operate on information encoded by quantum error-correcting codes. Yet, these circuits are largely designed by hand for individual cases, with some recent works incorporating machine learning for certain aspects. We formulate this problem as agentic evolutionary program synthesis, wherein a large language model, leveraging its pretraining knowledge and tool-use proficiency, evolves programs that define Clifford circuits. Crucially, the agent tests and refines its proposals by freely running Python code of its own, alongside a verifier that exhaustively checks fault tolerance. Our approach consistently finds fault-tolerant circuits for a wide range of curated tasks spanning the primary requirements of a quantum computer: logical state preparation, logical gate design, and logical routines such as code-switching and code-growth. The resulting programs are interpretable, exposing the design logic behind each circuit.
