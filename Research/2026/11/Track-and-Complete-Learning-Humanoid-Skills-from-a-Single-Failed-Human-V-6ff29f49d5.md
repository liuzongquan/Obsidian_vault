---
title: "Track-and-Complete: Learning Humanoid Skills from a Single Failed Human Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.36924"
tags: ["TRACC", "人形机器人", "失败视频"]
---

# Track-and-Complete: Learning Humanoid Skills from a Single Failed Human Video

提出TRACC从单段失败人类视频学习人形机器人技能，模仿可用轨迹并补全任务。

[阅读原文](https://arxiv.org/abs/2609.36924)

## 内容

arXiv:2609.36924v2 Announce Type: replace-cross
Abstract: Learning humanoid skills from videos typically requires a successful human demonstration, which often demands custom data collection. Although failures have traditionally been treated only as negative examples in robot learning, they can still reveal a usable trajectory prefix before the task fails, as well as the intended outcome. To leverage this information from a failed-attempt video, we propose TRACC, a pipeline that imitates the useful portion of the motion trajectory and then completes the task based on the inferred task outcome. The usable motion prefix serves as prior knowledge until the failure occurs, after which the task-completion reward guides the policy to learn the intended task goal without requiring a successful task trajectory. We evaluate our method on six in-the-wild failed human tasks from the Oops! dataset. Our experimental results demonstrate the effectiveness of the proposed approach for learning from failed attempts when no successful demonstration is available. Thus, these findings establish failed human videos as a viable source of supervision for humanoid skill learning.
