---
title: "LAGR: Language-Aware Grasp Re-Ranking for Task Oriented Grasping"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23858"
tags: ["LAGR", "任务抓取", "语言重排"]
---

# LAGR: Language-Aware Grasp Re-Ranking for Task Oriented Grasping

构建268万抓取标注数据集并提出LAGR，用语言条件重排器选择兼顾物理可行性与任务适配的抓取。

[阅读原文](https://arxiv.org/abs/2611.23858)

## 内容

arXiv:2611.23858v1 Announce Type: cross
Abstract: Grasping is a fundamental capability for robotic manipulation, with the appropriate grasp depending on the downstream task. For example, a hammer should be held by its handle for hammering but by its head when it is handed over. Selecting such a grasp requires consideration of two criteria: physical feasibility on the object and suitability for the task. Developing such an approach requires dense grasp labels with both feasibility and task scores on real observations, but existing task-oriented grasping datasets are small, synthetic, or costly to annotate. To address this gap, we construct a dataset of 2.68 million scored 5-DoF grasp annotations over 100,911 image-task pairs from $17$ object categories. Additionally, we introduce LAGR, a task-oriented grasp detection method that explicitly addresses both these challenges. Given vision-language inputs, LAGR first generates task-independent grasp proposals along with a physical feasibility score, and then scores the generated grasps with a language-conditioned re-ranker that reasons over all proposals jointly. Experiments show that LAGR outperforms the next best method by 9.3 percentage points. We further validate LAGR on real objects by executing task-oriented grasps with a Franka Research 3 robot.
