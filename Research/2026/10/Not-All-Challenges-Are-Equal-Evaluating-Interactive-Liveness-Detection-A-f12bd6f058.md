---
title: "Not All Challenges Are Equal: Evaluating Interactive Liveness Detection Against Real-Time Face Swaps"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16417"
tags: ["活体检测", "实时换脸", "动作挑战"]
---

# Not All Challenges Are Equal: Evaluating Interactive Liveness Detection Against Real-Time Face Swaps

评估交互式活体检测对抗DeepFaceLive/FaceFusion，动态手势窗口AUC达0.988。

[阅读原文](https://arxiv.org/abs/2610.16417)

## 内容

arXiv:2610.16417v1 Announce Type: new
Abstract: Remote identity verification assumes that a camera stream shows a live person, yet public real-time face-swap tools can replace that person before the stream reaches the verifier. Passive deepfake detectors generalize poorly to new generators, while interactive challenges are often selected without evidence of which gestures expose current attacks. We evaluate randomized gesture challenges in 108 live sessions with six subjects, 24 impersonated identities, and two face-swap tools, DeepFaceLive and FaceFusion, injected through a virtual camera. The static calibration segment reaches a session-level AUC of 0.878 with a frozen UCF spatial detector, while the mean across the active-gesture windows reaches 0.988. Pose and combined gestures have the highest point estimates, whereas expressions show no clear improvement. Hand occlusion against FaceFusion, configured with an occlusion mask, scores below the static baseline. The end-to-end time required to satisfy the validator also distinguishes attacks from genuine sessions, achieving a session-level AUC of 0.732, although this signal includes synthesis and transport delays. These results show that challenge sets should be tested against current attack configurations and that response time can provide an additional, deployment-specific signal.
