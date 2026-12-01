---
title: "RevGuard: Transactional, Version-Bound Contracts for LLM Document Editing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40161"
tags: ["RevGuard", "版本绑定契约", "文档编辑安全"]
---

# RevGuard: Transactional, Version-Bound Contracts for LLM Document Editing

提出RevGuard事务层，把指令编译为版本绑定的不可变编辑契约，144个LaTeX编辑回合中注入故障零提交。

[阅读原文](https://arxiv.org/abs/2611.40161)

## 内容

arXiv:2611.40161v1 Announce Type: new
Abstract: Large language model (LLM) agents increasingly modify persistent shared artifacts, but natural-language instructions do not define safe write authority when a workspace changes between read and commit. We present RevGuard, a transactional layer that compiles instructions into immutable, version-bound edit contracts and commits only the exact previewed state. Across 144 episodes on licensed, compilable LaTeX repositories, every episode terminated and no injected fault committed. An LLM compiler proposes contracts, an independent LLM verifier reviews them, and deterministic projection installs least privilege. Evaluation separates setup reliability, commit safety, and task utility. Verification improved normalized authorization in 7/48 paired contracts without observed protection loss, but did not establish a task-utility benefit: verified and compiler-only contracts succeeded in 46/48 episodes, and strict non-inferiority remained unresolved. In a descriptive 900-cell cross-model stress test, contract protocols committed zero faults, unmanaged patching baselines committed over one hundred each, and safe whole-file replacement succeeded in under five percent of tasks. One fail-closed setup left the stress test inconclusive; a versioned repair passed targeted compatibility tests. A Git three-way baseline produced 176 clean merges across 180 episodes, yet committed 123 controlled faults. These results support containment of tested faults in localized LaTeX edits, not semantic or factual correctness.
