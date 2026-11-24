---
title: "ColonoWorld: Camera-Controlled Full-Procedure Colonoscopy Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30372"
tags: ["ColonoWorld", "结肠镜", "视频生成"]
---

# ColonoWorld: Camera-Controlled Full-Procedure Colonoscopy Video Generation

提出ColonoWorld结肠镜世界模型，按相机轨迹和3D肠管生成全流程视频，轨迹误差降32%。

[阅读原文](https://arxiv.org/abs/2611.30372)

## 内容

arXiv:2611.30372v1 Announce Type: new
Abstract: Navigation systems in colonoscopy are advancing from guiding the endoscopist to steering the scope autonomously. Since an incorrect motion can injure the patient, developing and evaluating these systems calls for a world model of colonoscopy. Such a model must follow a commanded scope motion, keep the colon anatomy consistent, and show lesions and procedural events. Yet camera-controlled generators trained on general scenes lose the colon's structure under motion, and endoscopic generators offer no camera control. We present ColonoWorld, a colonoscopy world model conditioned on a camera trajectory and a coarse 3D tube of the colon, trained on in vivo videos. From a whole-colon tube, it generates a full cecum-to-rectum procedure, even for unseen colon shapes. It also places polyps, instruments, and irrigation at specified locations and times. ColonoWorld outperforms state-of-the-art video generators, reducing camera trajectory error by 32% and FVD by 29%. Our code and annotations will be released at https://aidaslab.github.io/ColonoWorld.
