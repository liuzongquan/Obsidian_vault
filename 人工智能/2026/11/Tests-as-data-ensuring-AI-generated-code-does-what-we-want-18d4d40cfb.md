---
title: "Tests as data: ensuring AI-generated code does what we want"
source: "Martin Fowler"
category: "人工智能"
score: 72
published: "2026-11-11T23:17:00+08:00"
link: "https://martinfowler.com/articles/tests-as-data.html"
tags: ["AI生成代码", "测试即数据", "agentic engineering"]
---

# Tests as data: ensuring AI-generated code does what we want

Matteo Vaccari提出用数据而非代码承载测试，作为人类与AI编码代理之间的契约。

[阅读原文](https://martinfowler.com/articles/tests-as-data.html)

## 内容

[![](https://martinfowler.com/articles/tests-as-data/card.png)](https://martinfowler.com/articles/tests-as-data.html)

Automated testing in the age of AI coding assistants is problematic:
when AI agents write both production and test code, developers risk losing
the assurance that automated tests protect against functional errors.
**Matteo Vaccari** makes three claims: (1) when AI writes the
code, developers become its customers; (2) therefore customer tests, not
developer tests, become the primary contract between humans and AI; (3)
moving that contract into test data rather than test code makes it easier
to protect it from unexpected modifications by coding agents. All of this
optimizes for human-readable tests that establish a contract between humans
and AI. While in the past DSL parsers and custom test runners were
expensive to write and maintain, now AI makes them cheap.

[more…](https://martinfowler.com/articles/tests-as-data.html)
