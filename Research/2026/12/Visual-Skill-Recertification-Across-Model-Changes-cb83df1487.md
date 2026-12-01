---
title: "Visual Skill Recertification Across Model Changes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39010"
tags: ["视觉技能", "模型变更", "再认证"]
---

# Visual Skill Recertification Across Model Changes

研究视觉技能在模型升级后的再认证，测试回放与预算重执行，发现技能价值跨域变号且无效应可检测翻转。

[阅读原文](https://arxiv.org/abs/2611.39010)

## 内容

arXiv:2611.39010v1 Announce Type: new
Abstract: Visual skills, programs choosing where a vision-language model looks before clicking, need recertification after model changes. Treating skills as replayable evidence policies, we test replay (the new model re-reads stored views, one request per task) and budgeted re-execution for KEEP/SUSPEND decisions on two desktop grounding benchmarks, with every preregistered maintenance decision frozen before any sealed application was touched. Scope: three models of one provider, two tier changes toward a larger model, one harness, decoding configuration and image contract; cross-family migrations, downgrades and dated snapshots are untested. In this regime skill value changes sign across domains (+10.4 to +17.7 points on ScreenSpot-Pro, -10.4 to 0.0 on our UI-Vision subsample), yet no effect detectably flipped after either model change (post hoc): the comparisons cannot test the case recertification is for. Pooled over skills, replay is close to unbiased where its click agrees with the new model's direct click without drift (partly by that cell's construction; not per skill), and falls short mainly where the old model's zoomed views all missed the target (exploratory). Without flips, fresh-run correction of replay did not pay off: the stratified correction's preregistered equal-budget advantage is not shown beyond the realised pool (two-stage resampling: 16 of 16 intervals against competitors include zero; exploratory), is untested beyond our fixed-count allocation, mostly shrinks once history noise is removed (post hoc), and at exact equal cost does not consistently beat uniform re-evaluation (post hoc). Replay alone scored at least as high as every per-skill, fixed-fraction budgeted policy (post hoc): the old decision reached the sealed-test oracle in 3 of 4 settings while pool estimates transferred imperfectly; in the fourth, replay's pessimism suspended harmful skills.
