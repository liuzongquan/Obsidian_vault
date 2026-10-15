---
title: "AutoResearch: An Execution-Grounded Multi-Agent Framework for Reliable Research Workflow Automation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.02520"
tags: ["AutoResearch", "多智能体", "科研自动化"]
---

# AutoResearch: An Execution-Grounded Multi-Agent Framework for Reliable Research Workflow Automation

提出AutoResearch，一个执行落地的多智能体科研工作流框架，含沙箱执行、代码修复、引文验证与声明审计。

[阅读原文](https://arxiv.org/abs/2607.02520)

## 内容

arXiv:2607.02520v2 Announce Type: replace-cross
Abstract: Automated research agents increasingly generate code, retrieve literature, and draft scientific artifacts, but they often fail to verify whether generated experiments execute correctly or whether cited sources support generated claims. We present AutoResearch, an execution-grounded multi-agent framework for reliable research workflow automation. AutoResearch couples sandboxed Python/PyTorch execution, iterative code repair, citation verification, claim-support auditing, decision control, and structured \LaTeX{} artifact generation. The system treats runtime errors, citation-verification failures, and review-agent feedback as practical filtering signals for generated research artifacts. In controlled evaluations on HumanEval, MBPP, a SciCode subset, citation-validation tasks, claim-support auditing, and small end-to-end workflow stress tests, AutoResearch improves execution success, citation validity, local claim support, and workflow completion relative to directly comparable baselines. Code-oriented agents are reported separately as partial comparisons. AutoResearch is intended as a reliability-oriented research assistant, not as a fully autonomous scientist or a standalone manuscript-quality benchmark. Source Code: https://github.com/raja21068/AutoResearch
