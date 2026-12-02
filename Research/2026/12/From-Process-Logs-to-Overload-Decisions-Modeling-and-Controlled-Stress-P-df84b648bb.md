---
title: "From Process Logs to Overload Decisions: Modeling and Controlled Stress Probing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01631"
tags: ["流程日志", "过载响应", "压力测试"]
---

# From Process Logs to Overload Decisions: Modeling and Controlled Stress Probing

研究从事件日志构建流程模型并预设过载干预，576个数据集实验显示保留负载行为降低响应成本，压力数据收集可降未来成本10.1%。

[阅读原文](https://arxiv.org/abs/2612.01631)

## 内容

arXiv:2612.01631v1 Announce Type: new
Abstract: A short surge in arriving cases can leave a process-aware information system congested long after arrivals return to normal: queues delay service, and repeated work adds load. Operators must choose both an intervention and a condition for activating it, often using logs collected under ordinary conditions. We study a preparation procedure that builds executable process models from event logs and engineer-specified assumptions, compares candidate interventions in simulation, and fixes an action and trigger before independent testing. Response cost combines accumulated unfinished-case time over the evaluation horizon with intervention charges.
In a factorial experiment with 576 independent datasets, retaining load-dependent behavior reduces mean no-action-normalized response cost by 0.0285. Supplying additional route constraints yields no detectable overall benefit. A paired experiment shows that preserving continuation decisions already announced by the runtime increases the relative value of model-selected stress observations. With these events retained, even a fixed stress-test program reduces mean future response cost by 10.1% relative to additional ordinary observations, without a demonstrated additional benefit from model-based test selection. The extra collection cost can be recovered through repeated use in some, but not all, process configurations. A simulator calibrated from a real loan-application log also yields lower response costs after stress-data collection.
The findings show how load modeling, event-recording choices and diagnostic costs affect the preparation of overload responses.
