---
title: "Trellis: Bringing Compiler-Guided Repair into Agentic Code Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.15238"
tags: ["Trellis", "编译器反馈", "代码修复"]
---

# Trellis: Bringing Compiler-Guided Repair into Agentic Code Generation

将增量编译器反馈与回滚搜索集成进OpenCode，编译率最高提升13%、测试通过率提升11%。

[阅读原文](https://arxiv.org/abs/2605.15238)

## 内容

arXiv:2605.15238v2 Announce Type: replace-cross
Abstract: Coding agents regularly generate programs that do not compile and require substantial tokens to repair. Yet most repairs are small and local to the edit that caused them. We present Trellis, a system that integrates incremental compiler feedback into code generation to improve code correctness while controlling repair costs. Trellis uses rollback-based search for targeted repair and asynchronous checking and checkpointing for efficient execution. We adapt Clang and tsc to Trellis's checker interface and integrate Trellis transparently into OpenCode. On C/C++ and TypeScript software engineering tasks, Trellis improves compilation rate by up to 13% and test pass rate by up to 11% with comparable token consumption to baseline OpenCode.
