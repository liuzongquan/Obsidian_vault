---
title: "Show HN: Turbotap – Open-Source CLI for AI Agents to Drive an iPhone over Wi-Fi"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 68
published: "2026-11-28T19:47:33+08:00"
link: "https://news.ycombinator.com/item?id=50676699"
tags: ["Turbotap", "iPhone自动化", "WebDriverAgent"]
---

# Show HN: Turbotap – Open-Source CLI for AI Agents to Drive an iPhone over Wi-Fi

开发者开源 Turbotap，基于 WebDriverAgent 让 AI Agent 通过 Wi-Fi 操控 iPhone 应用，实现无 API 场景的自动化。

[阅读原文](https://news.ycombinator.com/item?id=50676699)

## 内容

I’ve been trying to make more of my daily life AI-driven, and my iPhone was becoming the bottleneck. If an app didn’t have a web version, an MCP, or an API, I still had to pick up the phone and do it myself.

After lots of searching I finally found a solution that worked. I put a spare iPhone in developer mode, installed WebDriverAgent, and left it on my home Wi-Fi. WebDriverAgent is built on Apple’s official UI testing framework. It’s literally computer use for iPhone.

I tried mirroring the screen with AirPlay and even streaming a camera, but nothing beat WebDriverAgent. Stock WebDriverAgent was still slow in a lot of apps, so I patched it and had an agent keep improving it by trying it across tons of apps. That became Turbotap.

Now I can just ask AI to change a setting, stress-test my app on a real iPhone, or do something in an app I used to have to do by hand. Honestly, I built it out of irritation and increasing inflammation in my hands, but it’s unlocked so many things I can automate with LLMs. The AI can use the actual iPhone app the same way I would, even if there’s no web version, MCP, or API. That’s why I’m excited to share it.

You need Xcode on a Mac to sign and install WebDriverAgent over USB. Once it’s running, you can drive the phone headlessly from a Mac or Linux machine on the same Wi-Fi.

It’s free and open source. <https://github.com/Maxteabag/turbotap>

---

Comments URL: <https://news.ycombinator.com/item?id=50676699>

Points: 1

# Comments: 0
