---
title: "VISTA: Steering LLMs with Latent User Values Inferred from a Few Survey Answers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23702"
tags: ["VISTA", "用户价值观", "超网络"]
---

# VISTA: Steering LLMs with Latent User Values Inferred from a Few Survey Answers

VISTA从少量问卷答案推断用户价值画像并经超网络转为冻结LLM的引导干预，WVS上仅用6%题量保留94%收益。

[阅读原文](https://arxiv.org/abs/2610.23702)

## 内容

arXiv:2610.23702v1 Announce Type: new
Abstract: Personalizing a language model requires knowing what a person values, which stays largely consistent across tasks. Yet most methods either learn task-specific preferences or place the user's profile in the prompt, where models struggle to act on it. We introduce VISTA (Value-Informed Steering and Targeted Acquisition), which infers a latent profile from users' (full or partial) survey answers, and maps the profile through a hypernetwork to a user-specific steering intervention in a frozen LLM to select answer choices or generate free-text responses. Given the same evidence, VISTA matches or beats in-context profiles on synthetic preferences (Food2D), the World Values Survey (WVS), and PrimeX, without adding prompt tokens. To reduce the cognitive burden of completing full surveys, VISTA also chooses which questions to ask and when to stop: on WVS it stops after 6% of the questionnaire while retaining 94% of the full-history gain, where standard adaptive testing retains at most 42%. The dominant steering direction is an interpretable value axis on which VISTA places unseen users accurately. Our results point toward pluralistic alignment that adapts to individuals at deployable cost.
