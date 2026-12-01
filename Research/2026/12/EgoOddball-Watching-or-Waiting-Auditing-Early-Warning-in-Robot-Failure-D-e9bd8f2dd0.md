---
title: "EgoOddball: Watching or Waiting? Auditing Early Warning in Robot Failure Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38981"
tags: ["EgoOddball", "机器人故障检测", "评测审计"]
---

# EgoOddball: Watching or Waiting? Auditing Early Warning in Robot Failure Detection

指出机器人故障检测评测中时长本身即可刷分，冻结监测器测试下视觉增益仅AUROC 0.0035。

[阅读原文](https://arxiv.org/abs/2611.38981)

## 内容

arXiv:2611.38981v1 Announce Type: cross
Abstract: Robot failure monitors should earn credit for visual evidence, yet standard evaluation can also reward waiting. When alarms count at any step and rollouts stop at success, failures can remain observable longer than successes. EgoOddball audits this outcome-dependent exposure. It places a sensor-free clock inside each detector's calibration and alarm pipeline, bounds what episode length alone can earn, and compares methods on fixed-landmark risk sets and held-out settings, separating duration-driven scores from information available at decision time.
On five reproduced Failure Prediction at Runtime (FIPER) tasks, the clock matches or exceeds FIPER's balanced accuracy on four (0.971 versus 0.712 on PushT), yet never significantly exceeds its time-weighted accuracy. Across 25 released rollout sets from FIPER, Sentinel and SAFE, including real-robot rollouts, the length-only balanced-accuracy ceiling is at least 0.76 in 21. In a prespecified replication with a frozen GR00T N1.7 policy on 816 new episodes, changing only the termination rule raises clock-only balanced accuracy from 0.500 to 0.965 (difference 0.465, 95% CI [0.446, 0.481]). Frozen-monitor tests then quantify the visual pipeline increment. After a first 416-episode test fails its risk-set gate, a second 1,248-episode test finds an AUROC increase of 0.0035 [0.0007, 0.0062] beyond state/action feedback, below the prespecified 0.02 target (Carrot/Spoon, 24 fixed configurations per task).
Useful failure-onset warning and intervention benefits remain unestablished. EgoOddball gives monitor developers a reproducible check before attributing alarm performance to visual evidence beyond the information carried by elapsed time.
