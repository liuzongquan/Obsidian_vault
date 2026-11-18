---
title: "CrossEnv: Synthesizing Verifiable Cross-Environment Tasks for Long-Horizon Agent Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22777"
tags: ["CrossEnv", "跨环境任务", "长程Agent"]
---

# CrossEnv: Synthesizing Verifiable Cross-Environment Tasks for Long-Horizon Agent Training

用实体-工具图合成可验证的跨环境任务与课程，以更少训练样本取得有竞争力的表现。

[阅读原文](https://arxiv.org/abs/2611.22777)

## 内容

arXiv:2611.22777v1 Announce Type: new
Abstract: Executable synthetic environments provide scalable training tasks and verifiable feedback for long-horizon agents. Existing environment synthesis methods primarily generate tasks within individual environments. However, these tasks do not adequately capture real-world interactions across services, where actions in one service depend on information obtained from another. Synthesizing such tasks is challenging because data generated across environments must remain consistent to support executable and verifiable interactions. To address this challenge, we introduce CrossEnv, a framework that uses an entity-tool graph to identify connections between environments and aligns task-specific data to synthesize executable, verifiable cross-environment tasks. We further propose CrossEnv-Curriculum, which progresses from single-environment tool use to coordination across more environments and business domains, before introducing user interaction. Across four external benchmarks, combining cross-environment training data with this curriculum achieves competitive performance with fewer training examples. Further analyses support the benefits of cross-environment data and curriculum training, and provide evidence of transfer to new environment combinations, external tasks less similar to the training data, and longer workflows.
