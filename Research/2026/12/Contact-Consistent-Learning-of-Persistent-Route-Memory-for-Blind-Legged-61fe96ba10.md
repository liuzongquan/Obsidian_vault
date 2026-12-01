---
title: "Contact-Consistent Learning of Persistent Route Memory for Blind Legged Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38548"
tags: ["盲足式导航", "接触记忆", "CTLN"]
---

# Contact-Consistent Learning of Persistent Route Memory for Blind Legged Navigation

提出CTLN从本体感受历史蒸馏接触潜变量，提升盲足式机器人多步死胡同成功率至0.95。

[阅读原文](https://arxiv.org/abs/2611.38548)

## 内容

arXiv:2611.38548v1 Announce Type: new
Abstract: Legged robots can recover from collisions using proprioceptive feedback, but recovery does not imply route memory: that a later decision remembers what the contact revealed. We find that widening the privileged teacher that supervises such memory from contacted wall segments to the full map makes it a stronger controller and the distilled student worse, so the supervision boundary rather than teacher strength governs what transfers. Acting on this, we present Contact-to-Latent Navigation (CTLN), whose teacher sees only wall segments revealed by physical contact. CTLN distills a 32-dimensional contact latent from proprioceptive history and exposes it as an explicit, intervenable input to the navigation actor, aligning the latent on teacher trajectories before distilling latent-guided decisions on student-induced states. On held-out delayed-decision layouts, CTLN raises multi-step cul-de-sac success from 0.57 to 0.95 and cuts blocked-branch re-entry from 0.28 to 0.03 against a capacity-matched recurrent policy. The same ordering holds on hardware: with the relative target updated onboard from proprioception alone, CTLN reaches 0.87 success on a Lite3 quadruped against 0.33 for that policy and 0.07 for reactive recovery.
