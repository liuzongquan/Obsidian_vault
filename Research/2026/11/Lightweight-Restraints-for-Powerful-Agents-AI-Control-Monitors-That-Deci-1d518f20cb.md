---
title: "Lightweight Restraints for Powerful Agents: AI Control Monitors That Decide in One Forward Pass"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35673"
tags: ["Gleipnir", "AI控制监控", "单次前向"]
---

# Lightweight Restraints for Powerful Agents: AI Control Monitors That Decide in One Forward Pass

论文提出单次前向即可判定的轻量监控器Gleipnir，27B版本在六个AI控制基准上pAUROC 0.951、成本降229倍，但作为首道防线而非唯一保障。

[阅读原文](https://arxiv.org/abs/2611.35673)

## 内容

arXiv:2611.35673v1 Announce Type: new
Abstract: Monitors that review the actions of AI agents add cost and latency to every action they check, and the strongest monitors reason at length before they answer. We present Gleipnir, small open-weight monitors that learn the decision of a frontier teacher directly and score an agent trajectory in a single forward pass, together with a serving stack optimized for this workload. On a suite of six held-out AI control benchmarks, Gleipnir 27B matches the strongest reasoning monitor (0.951 against 0.942 mean pAUROC@20) at 229 times lower cost, and on a GPU rented at a long-term discount it scores 0.055 above the strongest decision model of the same cost. On attacks built to evade monitors and on reward hacking by other agents, Gleipnir, like other low-cost monitors, misses many harmful runs, so it suits a first line of defense rather than a sole safeguard. We release the code, teacher probabilities, weights and serving image under the MIT license at https://jazhyc.github.io/gleipnir-monitor.
