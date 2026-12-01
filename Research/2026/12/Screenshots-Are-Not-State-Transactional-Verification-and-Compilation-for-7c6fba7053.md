---
title: "Screenshots Are Not State: Transactional Verification and Compilation for GUI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39728"
tags: ["CommitJIT", "GUI Agent", "事务验证"]
---

# Screenshots Are Not State: Transactional Verification and Compilation for GUI Agents

提出CommitJIT把验证移到状态变更边界，HealthAdminBench静默错误率从61.5%降至1.9%。

[阅读原文](https://arxiv.org/abs/2611.39728)

## 内容

arXiv:2611.39728v1 Announce Type: new
Abstract: GUI agents still fail silently on multi-step enterprise tasks, reporting completion when a form was never submitted, a required tab or file was missed, a record was duplicated after a crash, or a policy was violated. Adding a vision-language critic before every step backfires for two structural reasons: small per-step false-positive rates compound exponentially with horizon length, and a single active-pane screenshot cannot observe off-screen tabs, closed folders, background files, or prior writes committed before a crash. We introduce CommitJIT, a runtime wrapper that moves verification from every visual step to state-mutating and policy boundaries (K << T). CommitJIT combines fast deterministic before-commit provenance, policy, and write-ahead saga logging with a graded post-write verification ladder, chrome-normalized local 4B visual checks with regime-matched calibration, and verified replay compilation that repairs across UI upgrades inside a stripped structural twin with zero raw field-value egress. Across six external benchmarks, open-source chaos suites (EnterpriseSessionBench, DesktopChaosBench, ExtraDup), and real Docker upgrades, CommitJIT cuts HealthAdminBench Silent Error Rate (SER) from 61.5% to 1.9% (N=52, p=9.3e-10) and from 62.0% to 2.0% on 50 held-out appeals tasks with 10 demos (p=1.9e-9); cuts 3-app ST-WebAgentBench SER from 95.5% to 27.3% (N=44, p=1.9e-9); eliminates duplicate writes across 64 multi-fault episodes (29.7% -> 0.0%, p=4.0e-6) and SIGKILL crashes across two model generations; lifts unseen-app OSWorld-Verified detection to 0.7905 AUROC at 6.9% FPR (N=160); and reaches 93.3% autonomous and 100.0% zero-egress survival across 60 Docker upgrades (0.0% SER). We also map three limits: unwritten clinic rules, ~45% non-visual desktop errors on pure pixels, and 40/105 H.264 RDP jitter false stops despite 0/105 wrong writes.
