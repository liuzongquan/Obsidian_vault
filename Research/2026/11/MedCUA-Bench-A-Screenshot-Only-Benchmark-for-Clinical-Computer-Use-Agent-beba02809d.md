---
title: "MedCUA-Bench: A Screenshot-Only Benchmark for Clinical Computer-Use Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.03203"
tags: ["MedCUA-Bench", "临床智能体", "基准"]
---

# MedCUA-Bench: A Screenshot-Only Benchmark for Clinical Computer-Use Agents

发布仅截图的临床计算机使用智能体基准，覆盖18个临床场景，最佳闭源模型严格成功率54.2%，真实OpenEMR上全部低于9%。

[阅读原文](https://arxiv.org/abs/2606.03203)

## 内容

arXiv:2606.03203v2 Announce Type: replace
Abstract: Computer-use agents could automate repetitive screen-based clinical work, but their reliability in medical graphical user interfaces remains largely unvalidated. Existing benchmarks focus on general web or desktop tasks and underrepresent medical software, which requires domain knowledge, exhibits markedly different UI design from mainstream applications, lacks public testing environments, and demands safety validation beyond task completion. We introduce MedCUA-Bench, an interactive benchmark for clinical computer-use agents. It covers 18 clinical scenarios across 10 medical domains, reconstructed from real product manuals and open-source medical systems to capture authentic clinical interfaces while avoiding licensing and privacy constraints. Each task ships with paired intent- and step-level goals to disentangle clinical reasoning from UI execution, and is evaluated by a deterministic checker over task completion and five clinical safety dimensions. Across 23 agents, the best closed-source model reaches 54.2% strict success, while all models remain below 9% on the real OpenEMR. Open-source agents average only 2.5%, with the best reaching 16.2%. MedCUA-Bench exposes the gap between current agents and reliable clinical software use, providing a reproducible testbed for future research.
