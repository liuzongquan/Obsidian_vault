---
title: "Verify then Steer: Progress Hallucination-Aware Recovery for Continuous Vision-and-Language Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32400"
tags: ["PHAR", "视觉语言导航", "进度幻觉"]
---

# Verify then Steer: Progress Hallucination-Aware Recovery for Continuous Vision-and-Language Navigation

识别导航中的进度幻觉，用残差流验证器加共形校准与bandit回退实现测试时路线恢复。

[阅读原文](https://arxiv.org/abs/2611.32400)

## 内容

arXiv:2611.32400v1 Announce Type: cross
Abstract: Vision-and-Language Navigation (VLN) requires an agent to follow language instructions to reach a target in an unseen 3D environment. However, existing methods still struggle to recover from route deviations at test time. We investigate this limitation through the lens of instruction progress, and trace it to a phenomenon we term progress hallucination: agents misinterpret off-route observations as evidence of task progress, causing their internal instruction progress to advance beyond the actual task stage and hindering recovery based on earlier sub-instructions. To address this failure mode, we propose PHAR (Progress Hallucination-Aware Recovery), a test-time recovery framework following a verify-then-steer paradigm. The verifier examines residual-stream representations of the Vision-Language Model (VLM) to identify mismatch of cross-modal evidence along the trajectories, and uses split conformal calibration to control false alarms. When an alarm is raised, the steering module uses a contextual bandit to adaptively select the rewind extent of instruction progress for online recovery. Through extensive experiments on R2R-CE and RxR-CE, our framework enhances the reliability of multiple state-of-the-art vision-language navigation methods at test time.
