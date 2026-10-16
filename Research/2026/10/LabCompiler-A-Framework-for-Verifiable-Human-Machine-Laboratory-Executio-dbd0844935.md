---
title: "LabCompiler: A Framework for Verifiable Human-Machine Laboratory Execution from Imperfect Protocols"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19550"
tags: ["LabCompiler", "实验协议", "人机协作"]
---

# LabCompiler: A Framework for Verifiable Human-Machine Laboratory Execution from Imperfect Protocols

提出把不完善自然语言实验协议编译为可验证人机流程的框架，并发布协议恢复基准。

[阅读原文](https://arxiv.org/abs/2610.19550)

## 内容

arXiv:2610.19550v1 Announce Type: new
Abstract: Closing the loop of AI-driven science requires reliably translating natural-language protocols into executable laboratory workflows despite protocol defects and heterogeneous hardware. Existing approaches often couple scientific interpretation with device-specific code generation, making errors difficult to localize and limiting reuse across laboratory platforms. We introduce LabCompiler, a robust protocol-to-execution framework that transforms imperfect natural-language protocols into verifiable human-machine workflows. Its protocol firewall diagnoses and repairs defects before compilation while preserving unaffected content, guided by troubleshooting knowledge accumulated through perturbation-guided self-evolution. A two-level, device-agnostic graph representation separates experimental semantics from hardware-specific implementation and supports capability-based device assignment with coordinated human execution. We further introduce a protocol recovery benchmark covering four controlled perturbation types and naturally occurring errors collected from protocols written by iGEM participants. Experiments show that LabCompiler outperforms frontier LLMs in protocol error correction while enabling coordinated human-machine execution across heterogeneous, partially automated laboratory settings.
