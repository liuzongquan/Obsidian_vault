---
title: "Mage-VL-Cowork: A Full Training Recipe to Learn Hybrid Computer Use From Evolved Harnesses"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40747"
tags: ["Mage-VL", "电脑智能体", "OSWorld"]
---

# Mage-VL-Cowork: A Full Training Recipe to Learn Hybrid Computer Use From Evolved Harnesses

提出Mage-VL-Cowork 4B混合电脑使用智能体，五阶段课程训练，OSWorld-Verified达66.0%，同参数规模SOTA。

[阅读原文](https://arxiv.org/abs/2610.40747)

## 内容

arXiv:2610.40747v1 Announce Type: new
Abstract: Effective computer-use agents (CUAs) should seamlessly combine visual GUI interaction with code and terminal execution within a single policy. We present Mage-VL-Cowork, a 4B hybrid CUA trained from a general multimodally aligned checkpoint through an end-to-end, progressive five-stage curriculum across midtraining, SFT, and RL. To power this curriculum at scale, Mage-CUA-Forge replaces per-task agent construction with reusable, skill-conditioned generation workflows and application-specific preparers, synthesizing 293,806 desktop and web tasks across 6,915 skills while reducing recurring per-task expenditure by 82.6%. Rather than directly distilling a default teacher, we evolve the teacher harness and instantiate specialized CUA harnesses to yield high-quality trajectories alongside stage-specific supervision. Mage-VL-Cowork-4B finally climbs to 66.0% on OSWorld-Verified through different training stages with more efficient reasoning cost, achieving state-of-the-art performance at its parameter size and pushing forward the frontier of on-device intelligence.
