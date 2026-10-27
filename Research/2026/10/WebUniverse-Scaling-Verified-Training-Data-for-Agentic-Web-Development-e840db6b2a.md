---
title: "WebUniverse: Scaling Verified Training Data for Agentic Web Development"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33149"
tags: ["WebUniverse", "前端开发Agent", "验证轨迹"]
---

# WebUniverse: Scaling Verified Training Data for Agentic Web Development

构建1.5万可执行任务环境与已验证轨迹，微调Qwen3.5-35B使WebGen-Bench准确率从34.5%升至63.9%。

[阅读原文](https://arxiv.org/abs/2610.33149)

## 内容

arXiv:2610.33149v1 Announce Type: cross
Abstract: Training agents for front-end web development requires demonstrations of code editing, execution, browser inspection and revision, yet public trajectories and reusable task environments remain limited. We introduce WebUniverse, a pipeline that constructs verifiable tasks with verified development trajectories from open-source repositories and real web pages. The tasks cover text-grounded application development in standalone and iterative settings and vision-grounded reproduction across pages and viewports. We collect agent trajectories for these tasks and verify the resulting applications against task-specific functional or visual requirements. We release WebUniverse-Env, containing 15K executable task environments, and WebUniverse-Mix, containing the corresponding 15K development trajectories with verification records and scores. Fine-tuning Qwen3.5-35B-A3B on WebUniverse-Mix raises the Vision2Web average score from 51.7 to 68.3, WebGen-Bench accuracy from 34.5% to 63.9%, and Web-Bench pass@2 from 12.2% to 23.1%. The resulting model also outperforms a public-data baseline trained with the same configuration and sample budget across all reported metrics. Ablations show complementary benefits from text and visual trajectories and continued gains as training data scales from 5K to 15K trajectories.
