---
title: "SWE-Nexus: Automated Composition of Software Engineering Tasks from Test Execution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20038"
tags: ["SWE-Nexus", "软件工程任务", "测试执行"]
---

# SWE-Nexus: Automated Composition of Software Engineering Tasks from Test Execution

提出SWE-Nexus从测试执行自动构建600个仓库级任务，最佳配置单次解决37.8%。

[阅读原文](https://arxiv.org/abs/2610.20038)

## 内容

arXiv:2610.20038v2 Announce Type: replace-cross
Abstract: Historical code changes provide convenient task boundaries, but do not identify which production functions selected tests exercise or support composing validated behaviors beyond a single change. We present SWE-Nexus, a fully automated pipeline that constructs repository-level implementation tasks from test execution. Four construction agents select tests, adapt tracing and evaluation protocols to each repository, and generate behavioral specifications. For each selected test file, tracing records an observed execution footprint of production function bodies. A scope is retained only if all expected scoring points pass in the original repository and masking the traced bodies causes at least one failure or error. Compatible scopes are composed deterministically, with shared functions counted once and every constituent test file revalidated under the complete combined mask. The benchmark contains 600 tasks from 105 repositories across six programming languages, including 116 atomic and 484 composite tasks. We evaluate 12 models under three agent scaffolds. The best configuration resolves 37.8% of tasks in one attempt, and scope-weighted scoring measures partial recovery. SWE-Nexus enables task construction from validated behavior beyond individual historical changes.
