---
title: "Which World-Model Errors Matter for Training Language Agents?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36982"
tags: ["世界模型", "GRPO", "优势变化查询"]
---

# Which World-Model Errors Matter for Training Language Agents?

分析文本世界模型哪些错误会扭曲GRPO学习信号，指出多为假成功，并提出按优势变化查询分配执行预算，四分之一检查即获7.5点提升。

[阅读原文](https://arxiv.org/abs/2611.36982)

## 内容

arXiv:2611.36982v1 Announce Type: new
Abstract: Language agents can practice in text world models instead of slow real environments, but simulated feedback is often wrong, and checking it by execution gives up the savings. Which errors are worth checking? Not necessarily the likeliest mislabels. Group-relative learners such as GRPO score each attempt against its peers, so errors differ sharply in how much they change the learning signal. In WebShop, executable and simulated feedback prove complementary. After a short executable warm-up, mixing them ends above either alone, while executing 40% fewer groups than executable training. Replay shows that simulator errors are common, nearly always distort advantages, and are mostly false successes. A group's reward structure, more than predictor accuracy, decides which checks change advantages most. These findings yield advantage-change querying, which spends scarce execution on the groups whose advantages a CPU classifier expects to change most. Continuing a world-model-trained policy with a quarter of groups checked, it gains 7.5 points of strict success over random checks. It also outperforms heuristic and error-based checks, improves other learners, and its selections transfer to frozen ALFWorld rollouts. World models should therefore be judged by which errors reach the learner, not by label accuracy alone.
