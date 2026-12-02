---
title: "How does an AI agent decide what a robot should do next? Four real-robot demos with PACE"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-12-01T22:02:38+08:00"
link: "https://discuss.huggingface.co/t/how-does-an-ai-agent-decide-what-a-robot-should-do-next-four-real-robot-demos-with-pace/192931"
tags: ["PACE", "机器人操作", "视觉反馈"]
---

# How does an AI agent decide what a robot should do next? Four real-robot demos with PACE

SeedSky团队发布PACE，展示铺毛巾、开瓶盖等四项真机任务中观测驱动动作决策的定性演示。

[阅读原文](https://discuss.huggingface.co/t/how-does-an-ai-agent-decide-what-a-robot-should-do-next-four-real-robot-demos-with-pace/192931)

## 内容

Fold a towel. Unscrew a cap. Pour water.

How does an AI agent turn visual observations into physical actions?

We’re the SeedSky team. Today we’re sharing PACE, our work on agent-guided robot manipulation across four real-robot tasks.

**What the demo shows**

* **Placement:** Adjusting the object’s orientation after an incomplete release.
* **Folding:** Using wrist-camera feedback to refine the next grasp point.
* **Cap opening:** Combining rotation, lifting, and visual checks to determine whether the cap has separated.
* **Pouring:** Aligning the bottle, controlling its tilt, and inspecting the result.

The focus is not just what the robot can do, but how observations inform its next action.

**Watch the demo**

[x.com](https://x.com/SeedSkyAI/status/2127762340393464002)

![](https://us1.discourse-cdn.com/hellohellohello/original/3X/1/e/1ea162c13776db9616bea6abac8ca8d465477bf2.png)

#### [SeedSky](https://x.com/SeedSkyAI/status/2127762340393464002)

[@SeedSkyAI](https://x.com/SeedSkyAI/status/2127762340393464002)

Fold. Twist. Pour.
What does an AI agent do between robot actions?
PACE connects camera observations to robot tool calls for placement, towel folding, cap opening and pouring.
Four real-robot demos, showing the actions and the decisions behind them. 1/3 [pic.x.com/x25UFwSZI7](https://x.com/SeedSkyAI/status/2127762340393464002/video/1)

[![

](https://pbs.twimg.com/amplify_video_thumb/2127762080749203456/img/W27AUjECUZiCRfli.jpg)](https://video.twimg.com/amplify_video/2127762080749203456/vid/avc1/480x270/ZwJp7LV99h9BXlxz.mp4?tag=14)

[1:50 PM - 1 Dec 2026](https://x.com/SeedSkyAI/status/2127762340393464002)

These are qualitative demonstrations rather than benchmark results. The decision panels are reconstructed from execution logs or field notes.

**What should we test next?**

We’re interested in testing changes in object positions, unfamiliar objects, and longer sequences involving different manipulation skills.

Which would you find most revealing?

Project: [SeedSky-PACE · Turning the Physical World into a Workspace for Coding Agents](https://seedsky.ai/papers/pace/index_en.html)

1 post - 3 participants

[Read full topic](https://discuss.huggingface.co/t/how-does-an-ai-agent-decide-what-a-robot-should-do-next-four-real-robot-demos-with-pace/192931)
