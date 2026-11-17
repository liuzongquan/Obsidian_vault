---
title: "Ask HN: Who's really winning with AI-Coding?"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 62
published: "2026-11-17T07:52:37+08:00"
link: "https://news.ycombinator.com/item?id=50525329"
tags: ["Claude Code", "代码漂移", "自证测试"]
---

# Ask HN: Who's really winning with AI-Coding?

HN 用户长文质疑 AI 编码：代码库变大后出现漂移和崩溃，生成的数百项测试从未失败但仍有大量 bug。

[阅读原文](https://news.ycombinator.com/item?id=50525329)

## 内容

I've noticed the same pattern across three different Claude-coded projects now. Initial velocity is strong, but starts to fade until returns are negative.

It seems a combination of changes in model behavior and increasing code base size—emphasis on the latter. The larger the code base and documented history/progress (e.g. through updates to completed work and instructions, as in .md files), the more drift starts to set in.

At a certain point, you get collapse. This is where it can't maintain consistency within a single unit of work. It can manifest, for example, as adding a similar element to a view, but styling it in a completely different manner than existing elements. It literally feels random.

It can also manifest as incoherent or poorly implemented logic and behavior. I've followed different advice, restructured projects, entered plan mode, added deterministic checks, styles, rules, etc. But, it feels like whack-a-mole and it's unclear that it actually adheres to these rules in the first place.

Then, there's the question of it moving the problem. In response to my complaints of inconsistent UI generation, it recommended a style check to run after its UI changes. Of course, that begs the question of why it doesn't just apply those rules in the initial generation.

But, I am at a place now where it spins up AI agents to do a full UI/UX review—Playwright and all. Yet, it's still drifting and not catching it. This is consistent with its unit tests—on my latest project it has now generated a suite of hundreds of somewhat time consuming tests that it constantly runs pre-commit, and not a single test has ever failed. Meanwhile, there have been a number of bugs. When questioned, it said it had been testing the "wrong layer" and had essentially generated self-confirming tests.

My question is who is *really* winning here? When querying Google, it points to so many claims of success and approaches that supposedly contribute to that success. But, when you break down the underlying source for those claims, it appears to be largely Reddit.

Yet, pressing it further reveals that virtually every actual study shows either little to no productivity gains or actual regression—particularly where experienced engineers are concerned. And some of those studies debunk the self-reported claims of exactly the kind you see on Reddit, etc.

So, who here has developed a quality production application of any complexity using AI coding? If anyone, which harness/model, and what techniques did you use? Also, can you point us to your repo?

---

Comments URL: <https://news.ycombinator.com/item?id=50525329>

Points: 3

# Comments: 3
