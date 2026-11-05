---
title: "ViBench 2.0: A Benchmark for Long-Horizon Software Building"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05620"
tags: ["ViBench 2.0", "长程软件构建", "Replit"]
---

# ViBench 2.0: A Benchmark for Long-Horizon Software Building

Replit发布ViBench 2.0，17个全栈产品241个需求，最强模型仅65%构建产出可用产品。

[阅读原文](https://arxiv.org/abs/2611.05620)

## 内容

arXiv:2611.05620v1 Announce Type: new
Abstract: On Replit, our agentic engineering platform, users now build entire products without writing code, through successive feature requests to an agent. Yet existing coding benchmarks evaluate single, fully specified tasks, and many are near saturation. We introduce ViBench 2.0, a benchmark for long-horizon software building that we use to select our platform's models. Its 17 full-stack web products, modeled on widely used software, grow over 241 feature requests and are judged only when finished, as a user would judge them: a browser agent runs 544 test plans, and a build passes only if every plan does, under a grading protocol validated to keep this strict score reliable. Evaluating nine models, we find a reliability gap: the three strongest pass up to 98% of test plans yet deliver a fully working product in at most 65% of builds, and no open-weight model delivers one. The gap is closing fast: across three releases of one model family, pass@1 on the public products rises from 3% to 53% while the cost per build falls by more than half. We release eight products with the harness and grader, hold out nine, and report lessons from production use.
