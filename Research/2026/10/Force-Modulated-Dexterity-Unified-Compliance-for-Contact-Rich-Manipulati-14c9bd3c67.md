---
title: "Force-Modulated Dexterity: Unified Compliance for Contact-Rich Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17161"
tags: ["FOMO-Dex", "力调制灵巧操作", "遥操作"]
---

# Force-Modulated Dexterity: Unified Compliance for Contact-Rich Manipulation

提出FOMO-Dex统一柔顺性公式，在四项接触丰富任务中减少过大接触力，提升演示数据采集效率。

[阅读原文](https://arxiv.org/abs/2610.17161)

## 内容

arXiv:2610.17161v1 Announce Type: cross
Abstract: Teleoperation is widely used to collect high-quality demonstrations for robot learning. Dexterous manipulation, however, requires coordinated control of motion and contact forces. Operators can specify motion, but struggle to reproduce the subtle force adjustments of human manipulation without feeling the robot's contacts. We introduce Force-Modulated Dexterity (FOMO-Dex), a unified compliance formulation for contact-rich manipulation. FOMO-Dex expresses nominal actions in coordinates defined by task geometry and contact structure. It applies force-driven motion corrections along selected directions while leaving the remaining command components unchanged. Across card picking, paper cutting, screwdriving, and nut-and-bolt assembly, FOMO-Dex reduces excessive contact forces compared with stiff control. A user study shows that operators collect more successful demonstration data per hour after brief practice. For policy learning, imitating the corrected actions improves card-picking success over imitating raw operator commands. Policies trained on FOMO-Dex demonstrations also achieve more rotation in nut-and-bolt manipulation and screwdriving than those trained on demonstrations collected with the stiff controller. Videos are shown on https://yingyuan0414.github.io/fomo-dex/ .
