---
title: "CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27116"
tags: ["CoEvoBench", "智能体协同进化", "递归改进"]
---

# CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?

论文提出CoEvoBench，让LLM作为研究者协同进化目标智能体的模型与harness，发现在交互任务上可行但长程编码罕见成功。

[阅读原文](https://arxiv.org/abs/2611.27116)

## 内容

arXiv:2611.27116v1 Announce Type: new
Abstract: The performance of an LLM agent depends on both its model and its harness, the code that mediates its interaction with tools and environments. Can LLM researchers drive this co-evolution as a recursive improvement process, deciding round after round which component to change when each change alters the value of the other? Existing benchmarks evaluate post-training or data research with the harness out of scope, or harness optimization with the model fixed, leaving this joint decision unmeasured. We introduce CoEvoBench, a benchmark that evaluates LLMs as researchers co-evolving the model and harness of a target agent across five agentic domains. Researchers start from a common base model and initial harness, train and revise within a 24-hour budget, and submit a model-harness pair that is scored on separate test tasks. Across five frontier researchers, the strongest closes more than four fifths of the gap to an instruction-tuned reference system, and co-evolution succeeds on interaction tasks but rarely on long-horizon coding. These results suggest that current LLMs can make a strong first improvement, but cannot yet turn feedback from an improved system into the next one. CoEvoBench provides a controlled testbed for measuring the research capabilities that recursive co-evolution requires.
