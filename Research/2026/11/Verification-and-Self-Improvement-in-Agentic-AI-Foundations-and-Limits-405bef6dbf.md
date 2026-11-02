---
title: "Verification and Self-Improvement in Agentic AI: Foundations and Limits"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.10611"
tags: ["智能体验证", "自我改进", "能力边界"]
---

# Verification and Self-Improvement in Agentic AI: Foundations and Limits

扩展任务相对验证框架，区分搜索增益与可接受任务覆盖变化，并用布尔程序修复智能体的36864次配对运行说明边界。

[阅读原文](https://arxiv.org/abs/2610.10611)

## 内容

arXiv:2610.10611v2 Announce Type: replace
Abstract: A self-improving agent can find accepted solutions more often without expanding the tasks its verification interface can accept. We extend task-relative verification with explicit support and transcript interfaces to distinguish search gains from changes in accepted-task coverage. A stage's native reach contains tasks accepted with default support; its closure frontier contains tasks accepted with any support the declared interface permits. A semantic containment criterion identifies the authority or exposure condition that every verified escape must violate, while guard-transfer invariance prevents a change of representation from being counted as a capability expansion. An executable Boolean-program repair agent makes the distinction concrete: over 36,864 paired runs, counterexample feedback reduces verifier calls without changing coverage, whereas an enforced permission change admits a new target with a proof excluding every old-interface program. Exact and uniformly gapped randomized verification share this account; independent majority amplification improves reliability while preserving the accepted language. Separate adaptive-selection contracts state what is additionally required to interpret a proposed successor's score as evidence of deployment improvement. Classical hierarchy results and finite audits provide supporting boundaries. The framework specifies the evidence needed to establish improved search, wider accepted capability, and reliable successor selection.
