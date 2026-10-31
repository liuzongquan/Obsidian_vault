---
title: "PathCowork: Learning from real-world pathology practice to build AI copilots"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39441"
tags: ["PathCowork", "病理智能体", "视觉定位"]
---

# PathCowork: Learning from real-world pathology practice to build AI copilots

提出PathCowork，将病理医生叙述检查过程转为视觉定位与诊断智能体监督。

[阅读原文](https://arxiv.org/abs/2610.39441)

## 内容

arXiv:2610.39441v1 Announce Type: new
Abstract: Medical AI learns from the answers doctors record, but rarely from how they interpret the evidence to reach them. Here we introduce PathCowork, a framework that turns pathologists' narrated examinations into supervision for visual grounding and procedures that guide diagnostic AI agents. Synchronized gaze, narration and navigation link visual findings to the process of interpreting them. Across 48 sessions from 16 pathologists, the platform captured 1,028 minutes of slide review. Using these data, we trained PathCowork-1T for server deployment and PathCowork-27B for local deployment, with improved visual grounding. Across five organ-specific evaluations, agents combining this grounding with recorded diagnostic procedures achieved primary task scores averaging 17.9 and 24.1 percentage points higher than Claude Code and Codex, respectively, with shorter processing times and lower inference costs. Compared to the state-of-the-art multiple-instance learning AIs, the PathCowork agent-proposed regions achieved higher prostate-grading scores with limited slide labels. PathCowork can also help construct pathology AI benchmarks where questions derived from the recordings identified difficulties in recognizing viewing context and rejecting inapplicable premises. In summary, PathCowork proposes a new paradigm to scale up the data collection and train pathology AI through transparent reasoning from diagnostic sessions, opening a path towards systems that learn directly from routine clinical practice.
