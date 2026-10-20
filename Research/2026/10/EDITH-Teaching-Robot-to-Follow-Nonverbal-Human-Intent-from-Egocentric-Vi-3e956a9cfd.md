---
title: "EDITH: Teaching Robot to Follow Nonverbal Human Intent from Egocentric Vision and Gaze"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.10276"
tags: ["EDITH", "非语言意图", "机器人"]
---

# EDITH: Teaching Robot to Follow Nonverbal Human Intent from Egocentric Vision and Gaze

提出EDITH机器人框架，用智能眼镜第一视角与注视流解析非语言意图，并分层执行子任务。

[阅读原文](https://arxiv.org/abs/2606.10276)

## 内容

arXiv:2606.10276v2 Announce Type: replace-cross
Abstract: For natural human-robot interaction, a robot must understand human intent expressed not only through language but also through nonverbal signals such as gestures and gaze. However, current robot policies rely on language instructions as the sole interface for conveying intent, leaving nonverbal signals unused and placing the full burden of communication. In this work, we present EDITH, a robot framework that captures the human's nonverbal signals through continuous streams of first-person view and gaze from smart glasses, and uses them alongside language instructions as inputs to the robot policy. Our hardware system streams the human's first-person view, gaze, and speech to the robot in real time, transcribing the speech into language instructions. To handle these rich but noisy signals, we design a hierarchical policy in which a high-level policy infers the human's intent and produces a sequence of subtasks, where each subtask is represented as a fine-grained instruction paired with a keyframe that grounds the intent in the scene (e.g., the frame where the human points at the target object). A low-level policy then executes these subtasks. In our experiments on human-robot interactive tasks, EDITH enables the robot to act on the human's nonverbal signals even when intent is expressed only briefly, and significantly reduces user effort to convey intent compared to using language instructions alone. Visit our project page for source code and real-robot demo videos.
