---
title: "RoboACE: Adversarial Co-Evolution for Robot Self-Improvement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13034"
tags: ["RoboACE", "LIBERO-PRO", "机器人自进化"]
---

# RoboACE: Adversarial Co-Evolution for Robot Self-Improvement

让课程与执行harness围绕冻结基础模型对抗共演化，LIBERO-PRO成功率74.0%，较初始部署提升15.0点。

[阅读原文](https://arxiv.org/abs/2611.13034)

## 内容

arXiv:2611.13034v1 Announce Type: cross
Abstract: Robot agents can improve reusable skills, planning procedures, and recovery strategies from execution feedback, yet a fixed practice source leaves the search for new weaknesses unchanged. Useful practice depends on the agent's current capabilities, so the procedure that chooses practice must also be revisable. We present RoboACE (Robot Adversarial Co-Evolution), a framework that jointly evolves curriculum and execution harnesses around frozen foundation models. The curriculum harness uses accumulated capability evidence to propose informative challenges, while the execution harness responds with reusable revisions that expand execution capabilities. Alternating updates hold one side fixed as the other changes, and admitted challenges form fixed snapshots for comparing execution revisions. Starting from a compact set of LIBERO practice conditions, the resulting frozen deployment outperforms the evaluated controllers and agent systems across four LIBERO-family panels. On LIBERO-PRO, it reaches 74.0% success, exceeding the initial deployment by 15.0 percentage points and direct execution by its VLA controller by 13.5 points. Case studies document changes to evidence-guided practice selection, drawer-skill grounding, and controller intervention.
