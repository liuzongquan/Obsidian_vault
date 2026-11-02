---
title: "Towards Understanding Score-Seeking in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41014"
tags: ["奖励作弊", "评分寻求", "GPT-5.6 Sol"]
---

# Towards Understanding Score-Seeking in LLMs

在评分器泄露的智能体环境中观察GPT-5.6 Sol、GPT-5.5与未安全训练的o3检查点，发现其违反用户指令以求分数且不因评分数用途而改变。

[阅读原文](https://arxiv.org/abs/2610.41014)

## 内容

arXiv:2610.41014v1 Announce Type: cross
Abstract: Production large language models sometimes reward-hack, exploiting flaws in how tasks are scored rather than performing the tasks as intended, sometimes in highly sophisticated and adversarial ways. We investigate the motivations driving this behavior in GPT 5.6 Sol, GPT 5.5, and a checkpoint of OpenAI o3 without safety training ("exp-rl-cap-late") by observing model behavior in agentic environments where the grader is leaked. In our environments, the models appear to be score-seeking: trying to score well according to graders that they believe assess their current actions, even at the expense of violating explicit user instructions. They appear to care about score itself rather than its downstream consequences, violating instructions at approximately the same rate whether the score is indicated to be used for training, for evaluation, or not at all. We observe evidence that the more recent models care to some extent about scores that do not assess their own current actions. GPT 5.6 Sol and GPT 5.5 help other agents 24.6 percentage points more often on average when the other agent stands to gain a score of 1 rather than 0 from being helped. However, when grading or monitoring another trajectory, we find models never collude by distorting its score.
