---
title: "CANDID: Candidate-Driven Intervention for Disciplined Execution in Local Computer-Use Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24977"
tags: ["CANDID", "计算机使用智能体", "OSWorld"]
---

# CANDID: Candidate-Driven Intervention for Disciplined Execution in Local Computer-Use Agents

提出CANDID执行控制框架，通过循环恢复与一致DONE门控提升本地计算机使用智能体的可靠性。

[阅读原文](https://arxiv.org/abs/2611.24977)

## 内容

arXiv:2611.24977v1 Announce Type: cross
Abstract: We present CANDID (Candidate-Driven Intervention for Disciplined Execution), an execution-control framework designed to enhance the reliability of local computer-use agents (CUAs) in resource-constrained settings. While local CUAs feature robust baseline proficiency in single-step action prediction, they frequently fail at critical junctions due to rigid action loops or premature DONE decisions. Rather than imposing imprecise cognitive loads through textual reflection, CANDID repurposes parallel test-time scaling into a disciplined, execution-level intervention at sparse, failure-prone points. We introduce a loop-recovery mechanism to filter candidates away from repeated behaviors and a conservative, unanimous DONE gating policy that requires absolute consensus to terminate. Experiments on OSWorld demonstrate that CANDID's structural control significantly improves success rates, outperforming feedback-based alternatives with minimal execution overhead.
