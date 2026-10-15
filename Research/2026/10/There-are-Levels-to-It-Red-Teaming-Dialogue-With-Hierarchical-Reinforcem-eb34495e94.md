---
title: "There are Levels to It: Red Teaming Dialogue With Hierarchical Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2508.04451"
tags: ["红队测试", "分层强化学习", "多轮攻击"]
---

# There are Levels to It: Red Teaming Dialogue With Hierarchical Reinforcement Learning

将红队测试建模为MDP并用分层RL训练攻击智能体，实现多轮攻击新SOTA。

[阅读原文](https://arxiv.org/abs/2508.04451)

## 内容

arXiv:2508.04451v2 Announce Type: replace-cross
Abstract: Red teaming is essential for securing Large Language Models, yet current automated methods remain limited by templates and single-turn attacks. To simulate the complex, interactive nature of real-world adversarial attacks, we introduce a novel red teaming paradigm designed to maximize expected cumulative harm through strategic interaction. By formalizing red teaming as a Markov Decision Process in a hierarchical reinforcement learning framework, we navigate the challenges of sparse rewards and long-horizon planning. Our generative agent learns diverse, multi-turn attacks using a token-level harm reward, consistently uncovering vulnerabilities that bypass baselines. This approach achieves a new state of the art and reframes LLM red teaming as a principled, trajectory-based process.
