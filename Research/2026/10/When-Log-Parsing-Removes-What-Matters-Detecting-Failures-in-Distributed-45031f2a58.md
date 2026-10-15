---
title: "When Log Parsing Removes What Matters: Detecting Failures in Distributed GPU Workloads"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14009"
tags: ["GF-Bench", "GPU故障检测", "日志解析"]
---

# When Log Parsing Removes What Matters: Detecting Failures in Distributed GPU Workloads

提出GF-Bench分布式GPU故障基准，含220个双GPU执行样本，评测显示解析日志下最强F1仅0.667，原始日志上LogPrompt达0.983但token与成本大幅上升。

[阅读原文](https://arxiv.org/abs/2610.14009)

## 内容

arXiv:2610.14009v1 Announce Type: cross
Abstract: Large AI models increasingly rely on distributed GPU execution, yet it remains unclear whether established failure analysis methods transfer effectively to this setting. We introduce GF-Bench, a PyTorch-based framework and dataset for generating diverse failures in distributed GPU workloads. The framework supports extensible workload and fault-injection logic; based on this design, the current release targets failures visible in multi-GPU communication logs and provides 220 labeled two-GPU executions covering normal runs, CUDA out-of-memory fail-stop failures, and persistent straggler fail-slow failures. Using GF-Bench, we evaluate three sequence-based methods (DeepLog, LogAnomaly, and LogBERT) and the LLM-based LogPrompt on parsed logs, and additionally evaluate LogPrompt on raw logs. On parsed inputs, no method reliably detects both failure classes, and the highest overall F1 score is 0.667. Raw inputs raise the overall F1 score of in-context LogPrompt to 0.983, at 9.0x its average input-token usage and 8.7x its per-run cost. These results expose a substantial trade-off between effectiveness and efficiency: generic log parsing lowers operational cost but discards the distributed execution context required for accurate failure detection. GF-Bench provides a reproducible basis for studying cost-efficient analysis methods and can be extended to additional GPU workloads and failure types.
