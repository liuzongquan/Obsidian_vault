---
title: "Attestation is All You Need: Toward a Zero-Trust Architecture for HPC AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32958"
tags: ["AEGIS", "HPC安全", "行为认证"]
---

# Attestation is All You Need: Toward a Zero-Trust Architecture for HPC AI Agents

提出AEGIS，用eBPF系统调用拦截与行为约束认证检测HPC AI智能体劫持，覆盖四类攻击且低延迟。

[阅读原文](https://arxiv.org/abs/2611.32958)

## 内容

arXiv:2611.32958v1 Announce Type: cross
Abstract: AI agents are beginning to automate data analysis, orchestration, and simulation steering in HPC environments, but they introduce a security problem that existing cluster defenses do not address: the hijacked authorized agent. An adversary can subvert an agent through prompt injection, poisoned shared data, compromised tools, or multi-agent coordination, then exfiltrate sensitive data through legitimate encrypted LLM API traffic. We propose behavioral attestation as a runtime defense for this setting. Our system, AEGIS, compiles task-derived behavioral constraints, monitors agent actions with ebpf-based syscall interception, verifies evidence against constraint profiles, correlates behavior across agents, and triggers slurm-level containment. On the real attestation path, AEGIS detects all four implemented attack classes with sub-second median latency at a 1-second interval and low measured verifier overhead. Controlled experiments show full attack-suite coverage, stronger detection than representative baselines, and no observed false positives on the evaluated benign workflows.
