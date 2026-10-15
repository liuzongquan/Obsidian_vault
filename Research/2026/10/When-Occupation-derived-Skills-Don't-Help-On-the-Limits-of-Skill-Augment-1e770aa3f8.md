---
title: "When Occupation-derived Skills Don't Help: On the Limits of Skill-Augmented Career Path Prediction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20186"
tags: ["职业路径预测", "技能表征", "ESCO"]
---

# When Occupation-derived Skills Don't Help: On the Limits of Skill-Augmented Career Path Prediction

发现显式技能表征在职业路径预测中相对强文本基线无实质提升，归因于文本与技能表示冗余及嵌入坍缩。

[阅读原文](https://arxiv.org/abs/2610.20186)

## 内容

arXiv:2610.20186v1 Announce Type: new
Abstract: Skills are widely assumed to play a central role in career transitions, motivating their use in career path prediction (CPP) systems. In this work, we critically examine whether explicit skill representations provide complementary signal beyond text-based job representations. We evaluate multiple strategies for incorporating skills into CPP models, including score fusion and neural architectures, under two conditions: predicted skills and ground-truth ESCO annotations. Surprisingly, across two benchmark datasets, none of these settings yield substantial improvements over strong text-only baselines. Even when using ground-truth skills, gains remain marginal and inconsistent. Through detailed analysis, we identify key factors underlying this result: high redundancy between textual and skill representations, limited discriminative power of ESCO's taxonomy, and representational collapse in skill embeddings. Furthermore, we find that skill prediction difficulty correlates with overall sample difficulty, limiting the potential for complementary signals. Our findings challenge the common assumption that explicit skill modeling inherently benefits career prediction and suggest that dense text representations already capture most skill-relevant information.
