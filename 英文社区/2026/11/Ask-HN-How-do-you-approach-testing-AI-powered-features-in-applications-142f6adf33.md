---
title: "Ask HN: How do you approach testing AI-powered features in applications?"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 62
published: "2026-11-30T17:54:21+08:00"
link: "https://news.ycombinator.com/item?id=50697831"
tags: ["AI功能测试", "eval", "电商搜索"]
---

# Ask HN: How do you approach testing AI-powered features in applications?

HN用户求教如何为电商AI搜索搭建测试与评测流程，控制幻觉与合规风险。

[阅读原文](https://news.ycombinator.com/item?id=50697831)

## 内容

Two of our e-commerce clients are adding AI search. One sells supplements, the other sells lingerie and sex toys. Both are established brands.

What I need to check:

- it understands what the shopper means, not just keywords
- it only recommends the client's own products
- it follows the system prompt rules
- no health claims on supplements, and no adult weird results (gender complications and what not) - do not want this to turn into social media outrage/memes for them.

My Current plan is : a few shopper profiles, a set of queries for each, run them and check the results against what we expect. Not sure that's enough.

- Do you use a tool for this, or build your own?
- How do you decide if a result is good or bad? I am planning on running separate AI models against it,
- How would evals look like for this?
- If you use another AI to check results, how do you keep token costs down? (playing with limited budget)
- How you would automate something like this?
- What do you still check by hand?

Anything from real projects helps, even if it's messy.

---

Comments URL: <https://news.ycombinator.com/item?id=50697831>

Points: 1

# Comments: 0
