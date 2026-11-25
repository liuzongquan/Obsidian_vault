---
title: "Show HN: Lightscale AI – A language for LLMs to write business software"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 76
published: "2026-11-25T15:36:21+08:00"
link: "https://news.ycombinator.com/item?id=50639615"
tags: ["Lightscale AI", "LLM编程语言"]
---

# Show HN: Lightscale AI – A language for LLMs to write business software

瑞士团队发布为 LLM 编写业务软件而设计的编程语言与编译器运行时，主打安全、速度与低 token 成本。

[阅读原文](https://news.ycombinator.com/item?id=50639615)

## 内容

I am Luc, one of the co-founders of Lightscale AI. I have background in programming languages (ETH Zurich) and we are small team in Zug, Switzerland. As more and more code is now written by LLMs and few people have time to review the generated code, we came up with the idea to revise the actual stack below the LLMs: The programming language with its compiler and runtime system, all designed from scratch for AI authorship, not for humans.

We have three goals:
1. Security and stability by language design: Some classes of errors are removed by abstraction as the AI never writes that code, but the compiler and runtime implement it fully. Others are reduced by rigid compiler checks and very strict language rules (no fun for humans to code).
2. Speed. We designed the language to reduce tokens, by throwing out a lot of complexity and legacy of classical languages. Our target is about a minute from prompt to deployment on average.
3. AI cost. The language is designed for mid-tier LLMs, with little or no reasoning effort. This is why we can offer prompting for free (no credit, but account sign-up is needed). We charge for longer hosting or source export.

For now, we focus on business application, but plan to extend the approach to general-purpose software.
Longer write-up: [https://lightscale.ai/articles/why-llms-need-their-own-progr...](https://lightscale.ai/articles/why-llms-need-their-own-programming-language/)

Happy to hear your feedback.

---

Comments URL: <https://news.ycombinator.com/item?id=50639615>

Points: 5

# Comments: 1
