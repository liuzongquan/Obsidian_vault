---
title: "EgoSOS: Benchmarking Streaming Off-Screen Sound Understanding for Proactive Egocentric Assistants"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01461"
tags: ["EgoSOS", "画外音理解", "第一视角"]
---

# EgoSOS: Benchmarking Streaming Off-Screen Sound Understanding for Proactive Egocentric Assistants

提出EgoSOS流式基准，评估第一视角助手的画外音理解与主动提醒，含2249个问题，发现14个模型在感知与决策均远低于人类。

[阅读原文](https://arxiv.org/abs/2612.01461)

## 内容

arXiv:2612.01461v1 Announce Type: new
Abstract: Omni-modal LLMs perceive streaming video and audio, making them natural candidates for proactive egocentric assistants that speak up without being asked. In egocentric streams, the sounds of objects outside the wearer's view often change, such as a microwave beeping once heating is done, and a wearer busy with another task may miss these changes. To alert the wearer to such changes, an assistant must perceive off-screen sounds and use this perception to decide when to speak up, staying silent for changes the wearer likely already knows about, such as those in view or made by the wearer. However, existing benchmarks mainly target on-screen sounds and test perception and the decision on different sources, so they cannot tell which one causes a wrong alert. We therefore introduce EgoSOS, a streaming benchmark that evaluates off-screen sound understanding and proactive alerting on the same sound sources, with 2,249 human-verified questions from 380 Ego4D and EPIC-KITCHENS clips. All 14 models we evaluate fall well below humans, failing in perception by attributing off-screen sounds to visible objects and reporting changes for continuing sounds, and in the decision by speaking up for the wrong changes and at the wrong times. To isolate the decision from perception, we give models each sound source's annotated identity, state, and visibility, with which they largely solve perception questions but still struggle with decision questions about the same changes. EgoSOS thus separates perception and decision as two bottlenecks, which our training-free baselines narrow but do not close. We will release the EgoSOS benchmark soon.
