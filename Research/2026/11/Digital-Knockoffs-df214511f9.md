---
title: "Digital Knockoffs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28482"
tags: ["激活引导", "人格校准", "贝叶斯优化"]
---

# Digital Knockoffs

用激活引导加贝叶斯优化校准LLM多维人格，五轮平均绝对误差均低于提示与引导基线。

[阅读原文](https://arxiv.org/abs/2611.28482)

## 内容

arXiv:2611.28482v1 Announce Type: new
Abstract: Social simulations often use language model agents to represent people who differ on several measurable traits. However, describing a trait profile in a prompt does not guarantee the agent will express each trait at its intended level. We propose a method that calibrates agents to multidimensional profiles using activation steering: (i) extract steering directions for each trait, (ii) learn a shared mapping from steering strengths to measured trait scores, and (iii) search for a steering intervention for each target. We use Bayesian optimization for this search and evaluate the method on the Big Five personality scores of 500 OpenPsychometrics respondents. In each of five rounds, the assigned interventions yield lower mean absolute error across respondents than the prompting and steering baselines. Further, the model's responses to a given intervention yield the same trait profile regardless of whose target motivated it, so a poor match for one respondent can be the best match for another. When we match each respondent to the closest profile found across all tested interventions, Bayesian optimization yields 16.6% lower mean absolute error than uniform random search at the same evaluation budget. Our method thus offers a way to build social agents whose measured traits dovetail with those of the people they seek to represent. Whether this closer fit translates to improved predictions of downstream behavior remains an open question.
