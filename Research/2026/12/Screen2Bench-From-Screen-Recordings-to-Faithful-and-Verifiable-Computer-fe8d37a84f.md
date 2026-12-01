---
title: "Screen2Bench: From Screen Recordings to Faithful and Verifiable Computer-Use Benchmarks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39246"
tags: ["Screen2Bench", "Computer-use", "基准生成"]
---

# Screen2Bench: From Screen Recordings to Faithful and Verifiable Computer-Use Benchmarks

提出Screen2Bench，用多Agent从屏幕录制重建交互环境并生成带可执行验证器的计算机使用基准，在医疗应用上验证。

[阅读原文](https://arxiv.org/abs/2611.39246)

## 内容

arXiv:2611.39246v1 Announce Type: cross
Abstract: Evaluating computer-use agents in realistic environments is challenging, particularly in healthcare, where access to proprietary applications is often restricted. Screen recordings offer a practical alternative for constructing computer-use benchmarks without direct access to these applications. We present Screen2Bench, a multi-agent orchestrator implemented as a Claude Code plugin that automatically constructs computer-use benchmarks from screen recordings by reconstructing interactive environments and generating evaluation tasks with executable verifiers. Screen2Bench coordinates specialized agents to reconstruct recorded interfaces, independently assess their fidelity, and validate task verifiers against correct and incorrect task executions. To systematically assess the quality of the resulting benchmarks, we evaluate environment fidelity and task quality using multiple metrics and introduce two measures: task preference, which assesses how well generated tasks cover and evaluate recorded workflows, and check strength, inspired by mutation testing in software engineering, which quantifies the extent to which task verifiers detect incorrectly entered values. We evaluate our approach across three simulated healthcare applications by comparing Claude Code with and without the plugin under matched conditions, using identical screen recordings, base models (Claude Opus 5.5, Claude Sonnet 5.5, or Claude Haiku 5.5), and model effort levels. With Claude Opus 5.5, Screen2Bench wins 71 of 72 metric-level comparisons, including all comparisons on environment fidelity, with one tie and no losses. It wins 67 of 72 with Claude Sonnet 5.5 and 64 of 72 with Claude Haiku 5.5. These findings demonstrate the potential of reconstructing interactive environments and verifiable evaluation tasks from screen recordings to support scalable and reproducible benchmarking of computer-use agents.
