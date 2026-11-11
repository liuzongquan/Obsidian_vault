---
title: "aws-emulator"
source: "Simon Willison's Weblog"
category: "综合"
score: 70
published: "2026-11-12T05:18:30+08:00"
link: "https://simonwillison.net/2026/Nov/11/aws-emulator/"
tags: ["aws-emulator", "Rust", "Agent集群编码"]
---

# aws-emulator

Simon Willison介绍AWS官方本地服务模拟器aws-emulator，该项目三周内由Agent集群提交近3万次commit。

[阅读原文](https://simonwillison.net/2026/Nov/11/aws-emulator/)

## 内容

**[aws-emulator](https://github.com/aws/aws-emulator)**

Finally, an official emulator from AWS to run tests against a local clone of their many different services without having to provision a paid API key to do so.

It's written in Rust by a huge swarm of agents - 29,684 commits in the first three weeks of the project. Swaminathan (Swami) Sivasubramanian wrote about [how it came to be](https://www.allthingsdistributed.com/2026/11/aws-emulator-and-the-engineers-job-when-agents-write-the-code.html) in a guest post on Werner Vogels' blog.

It currently requires Docker to run on macOS or Windows. I'm hoping they fix that in the future - it would be great if you could download a single binary and use that as part of a standard test suite in other languages and on other platforms.

Tags: [amazon](https://simonwillison.net/tags/amazon), [amazon-web-services](https://simonwillison.net/tags/amazon-web-services), [testing](https://simonwillison.net/tags/testing), [werner-vogels](https://simonwillison.net/tags/werner-vogels), [ai](https://simonwillison.net/tags/ai), [rust](https://simonwillison.net/tags/rust), [docker](https://simonwillison.net/tags/docker), [generative-ai](https://simonwillison.net/tags/generative-ai), [llms](https://simonwillison.net/tags/llms), [agentic-engineering](https://simonwillison.net/tags/agentic-engineering)
