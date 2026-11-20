---
title: "SkillLens: Action-Guided Dense Visual Dynamics for Proficiency Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25712"
tags: ["SkillLens", "技能熟练度", "Ego-Exo4D"]
---

# SkillLens: Action-Guided Dense Visual Dynamics for Proficiency Estimation

提出SkillLens以原子动作描述引导密集视觉动态提取，Ego-Exo4D熟练度估计准确率0.542。

[阅读原文](https://arxiv.org/abs/2611.25712)

## 内容

arXiv:2611.25712v1 Announce Type: new
Abstract: Human proficiency estimation is challenging because skill is a high-level and often subjective property that is not captured by action identity alone. Existing approaches leverage multimodal observations such as ego-exo video, gaze, pose, and inertial signals, but the gap between sensor-level evidence and abstract proficiency labels remains difficult to bridge. We present SkillLens, a proficiency estimation framework that uses atomic action descriptions as temporal guidance, rather than direct semantic supervision, to localize proficiency-relevant windows for dense visual-dynamics extraction. Each window is summarized into an action-dynamics feature and scored by a high-low prototype margin against higher- and lower-proficiency executions from the same activity-action category. Fusing these ego/exo PDM cues with a global ego-exo-gaze baseline through CORAL ordinal calibration, our method achieves 0.542 accuracy on Ego-Exo4D. Our project page is available at https://skill-lens.net/
