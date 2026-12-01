---
title: "ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39194"
tags: ["ATLAS", "人形机器人", "全身操作"]
---

# ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video

提出ATLAS，从单段人类视频和提示编辑人形机器人全身移动操作，真机抓取成功率经在线修正从25%升至63%。

[阅读原文](https://arxiv.org/abs/2611.39194)

## 内容

arXiv:2611.39194v1 Announce Type: cross
Abstract: Scaling humanoid whole-body intelligence is often pursued through large-scale training of vision-language-action (VLA) or world action models (WAMs). We present ATLAS (Agentic Test-time Learning and Adaptation System), an agentic harness that edits human motion for humanoid loco-manipulation from one human video demonstration and one prompt. The harness splits the motion into navigation and interaction phases as specified by a pretrained agent, plans the navigation, and aligns each interaction phase with the target object by its affordance and perceived geometry; a frozen whole-body tracker then follows the edited reference. During execution, online model-based RL mitigates the tracking gap between the edited reference and the robot's motion, while a slow system lets the agent refine the harness's grounding of each scene from robot observations. To the best of our knowledge, ATLAS is the first agentic whole-body intelligence system to achieve this without task-specific robot demonstrations, VLA or WAM training, or task-specific simulation training. We demonstrate ATLAS on a real humanoid performing coordinated whole-body loco-manipulation, including tasks that combine stair traversal with object manipulation, using only onboard sensing. A force loop that estimates the contact force from the arm's joints also extends the harness to force-controlled contact. In both simulation and real-world experiments, ATLAS acquires skills from one human video demonstration and one prompt per task and transfers them across objects and scenes. On real-robot floor picks of three objects, online correction raises success from 25% to 63%. On three whole-body pick tasks of the SIMPLE benchmark, a single human video serves all three tasks, and ATLAS succeeds in 29, 28 and 30 of 30 episodes with onboard sensing, competitive with VLA, WAM and imitation policies fine-tuned on 100 robot demonstrations per task.
