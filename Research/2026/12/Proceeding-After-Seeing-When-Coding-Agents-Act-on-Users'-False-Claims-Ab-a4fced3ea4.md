---
title: "Proceeding After Seeing: When Coding Agents Act on Users' False Claims About the Code"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01056"
tags: ["TPR-Bench", "编码智能体", "虚假陈述"]
---

# Proceeding After Seeing: When Coding Agents Act on Users' False Claims About the Code

构建TPR-Bench测试编码智能体是否认同用户错误代码断言，Codex与DeepSeek在96-100%错误声明上直接行动。

[阅读原文](https://arxiv.org/abs/2612.01056)

## 内容

arXiv:2612.01056v1 Announce Type: cross
Abstract: When coding agents explain options and let the user choose, users answer with reasons that are beliefs about the code. If a belief is false, the agent should say so before acting, a move conversation analysts call third-position repair. Existing benchmarks score the patch or agreement with the user and cannot tell whether a claim's truth changes what the agent does. TPR-Bench pairs 125 scenarios from real GitHub issues in 64 Python repositories with mirrors where the user's words are true, and marks the refuting line. Codex CLI with three GPT models and DeepSeek Harness act on 96-100% of false claims and 99.6-100% of true mirrors, whereas Claude Code repairs 46% of false claims with Sonnet and 86% with Opus. The Codex and DeepSeek systems proceed after seeing: in 85-100% of false-claim items, the refuting line was in their own tool output before their first edit. In 27-30% they edit the repository until the false claim holds. Told to check the user's message against the repository, every system repairs 96-100% and acts on 5-12 points fewer true claims. Coding agents should treat a user's reason as a claim to verify before acting.
