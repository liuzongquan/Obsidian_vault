---
title: "D-Skill: Distilling Teacher Knowledge through Agent Skills"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28914"
tags: ["D-Skill", "技能蒸馏", "智能体"]
---

# D-Skill: Distilling Teacher Knowledge through Agent Skills

提出D-Skill，将教师智能体行为优势离线蒸馏为自然语言技能，无需更新学生权重。

[阅读原文](https://arxiv.org/abs/2610.28914)

## 内容

arXiv:2610.28914v1 Announce Type: new
Abstract: Frontier language-model agents excel at complex tasks, but high inference costs make transferring their capabilities to smaller models essential. Traditional knowledge distillation achieves this through parameter updates, requiring access to the student's weights and additional training compute while encoding the transferred knowledge implicitly in the parameters. We introduce D-Skill, a framework that treats the teacher as a black box and distills its behavioral advantage into an interpretable natural-language skill by analyzing paired rollouts and identifying behavioral divergences and agreements. The resulting lessons are consolidated offline, with any compatible skill-update backend, into a skill document that is provided to the student at inference time. D-Skill constructs the skill entirely offline from fixed trajectories, without labels, further environment interaction, or weight updates after rollout collection. Across SpreadsheetBench-Verified, ALFWorld, and chess puzzles spanning multiple teacher-student pairs, D-Skill closes 75%-95% of the teacher-student gap without touching model weights. After a single offline pass over the paired traces, D-Skill outperforms one-epoch SFT baselines and remains competitive with multi-epoch SFT. Under the same model family, the resulting student also incurs 5.7x-8.3x lower inference cost per task than the teacher. Our results demonstrate that natural-language skill distillation offers a performant, interpretable, and efficient alternative to weight-based capability transfer.
