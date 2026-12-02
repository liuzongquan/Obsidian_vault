---
title: "StealthDrift: Stealthy Physical Mislocation Attack against Vision-based Autonomous Driving Systems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00358"
tags: ["StealthDrift", "对抗补丁", "自动驾驶攻击"]
---

# StealthDrift: Stealthy Physical Mislocation Attack against Vision-based Autonomous Driving Systems

StealthDrift用动态对抗补丁缓慢偏移目标检测位置以规避时序一致性防御，开环与实车实验成功率70%以上。

[阅读原文](https://arxiv.org/abs/2612.00358)

## 内容

arXiv:2612.00358v1 Announce Type: new
Abstract: Spatiotemporal consistency defenses aim to detect physical adversarial attacks on vision-based autonomous driving systems using reconstructed object components, triangulated scene geometry, or ego-vehicle kinematics. These defenses report high detection rates, but each calibrates its alarm threshold on benign driving data, implicitly assuming that an attack will cause an abrupt change in the perceived scene.
We present StealthDrift, an attack that uses dynamic adversarial patches to gradually shift an object's detected location. Its optimization limits both the magnitude and rate of the target shift and accounts for the defenses' alarm criteria. We evaluate StealthDrift against four defenses across YOLO-based and bird's-eye-view perception systems. Average attack success rates are 73.2% on nuScenes, 89.8% in closed-loop CARLA-Apollo simulation, and 70% in physical driving experiments involving two vehicles. The closed-loop trials show that object mislocalization can lead to unsafe control actions.
Our analysis shows that detection continuity and bounding-box stability are important for sustained evasion. However, controlled directional drift transfers less readily across the tested models than object hiding does. Guided by these observations, we develop a prototype defense that uses model diversification to disrupt cross-model transfer and monitors the resulting temporal inconsistencies to detect and mitigate the attack. The prototype detects 100% of attacks at a 3% false-positive rate in the evaluated setting. These results extend the study of adversarial attacks on object detection to stealthy drift and identify a way to mitigate it.
