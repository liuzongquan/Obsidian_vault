---
title: "PaperAudit-Bench: Benchmarking Error Detection in Research Papers for Critical Automated Peer Review"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.19916"
tags: ["论文错误检测", "自动评审", "Qwen3-14B"]
---

# PaperAudit-Bench: Benchmarking Error Detection in Research Papers for Critical Automated Peer Review

发布含220篇论文2200余处注入错误的PaperAudit-Bench，Qwen3-14B在Detection@1达55.8% F1。

[阅读原文](https://arxiv.org/abs/2601.19916)

## 内容

arXiv:2601.19916v2 Announce Type: replace
Abstract: Large language models (LLMs) can generate fluent peer reviews but often miss sparse, subtle, and document-level scientific errors. We introduce PaperAudit-Bench, a benchmark for evaluating paper-level error detection and error-aware automated review. It comprises (1) PaperAudit-Dataset, 220 high-quality AI/ML papers containing more than 2,200 controlled synthetic errors across eight categories, and (2) PaperAudit-Review, an evidence-aware framework that links structured error detection to review generation. Experiments across models, error categories, paper sections, and analysis depths show that sparse long-context auditing remains challenging for current LLMs. Conditioning review generation on explicit, manuscript-grounded error evidence produces more conservative and discriminative assessments that align more closely with human judgments than representative automated-review baselines. The dataset also supports post-training compact detectors through SFT and RL; Qwen3-14B achieves 55.8% F1 at Detection@1 under a fixed held-out protocol. A PubPeer transfer study and deployment in ScienceOne, a scientific foundation-model platform led by the Chinese Academy of Sciences, further illustrate practical applicability.
Code and Dataset Page: https://github.com/TU2021/PaperAudit
ScienceOne Manuscript Review: https://www.scienceone.cn/lit/#/assistant
