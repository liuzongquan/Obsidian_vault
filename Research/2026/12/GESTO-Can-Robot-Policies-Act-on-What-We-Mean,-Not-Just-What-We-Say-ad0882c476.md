---
title: "GESTO: Can Robot Policies Act on What We Mean, Not Just What We Say?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01063"
tags: ["GESTO", "手势指令", "VLA策略"]
---

# GESTO: Can Robot Policies Act on What We Mean, Not Just What We Say?

提出GESTO基准，27个需结合手势理解的双臂任务，八个策略最高类别成功率仅18.5%。

[阅读原文](https://arxiv.org/abs/2612.01063)

## 内容

arXiv:2612.01063v1 Announce Type: new
Abstract: Human instructions are often multimodal: people pair words such as "put that there" with gestures specifying objects, step orders, sets, or motion constraints. Because the gesture ends before the robot moves, a policy must interpret words and gesture together and retain the constraint until execution. Standard benchmarks state the full task in words, hiding that most vision-language-action policies condition on their latest observation alone. We introduce GESTO, 27 simulated dual-arm tasks in which a rendered hand gesture supplies the object, order, set, or motion constraint left open by the words. In each task, the words stay identical across answers, a scene is kept only when a scripted expert completes every checked answer from the same start, and trajectory-level detectors on nine diagnostic tasks score answer selection apart from execution. Across eight policies, category success is at most 18.5%, and standard-input $\pi\_{0.5}$ chooses at chance on the diagnostic tasks. Given three cached gesture keyframes, per-task fine-tuned $\pi\_{0.5}$ chooses the gestured answer in 86.5% of episodes, matches verbal specification, and follows swapped gestures; under delayed hand entry, it retains this gain with hand-aligned frames or varied-onset training. When gesture frames are retained, fine-tuned $\pi\_{0.5}$ reads them; standard policies fail because their inputs discard instructions that end before execution. Code and benchmark will be made publicly available.
