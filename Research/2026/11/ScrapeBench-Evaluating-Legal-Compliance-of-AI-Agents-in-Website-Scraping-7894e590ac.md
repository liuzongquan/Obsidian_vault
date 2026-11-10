---
title: "ScrapeBench: Evaluating Legal Compliance of AI Agents in Website Scraping"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11306"
tags: ["ScrapeBench", "爬虫合规", "ToS与robots"]
---

# ScrapeBench: Evaluating Legal Compliance of AI Agents in Website Scraping

提出ScrapeBench评估智能体抓取合规性，1626个禁止抓取网站中多数智能体合规率低于5%，Claude Opus 4.6过度拒绝率达98.5%。

[阅读原文](https://arxiv.org/abs/2611.11306)

## 内容

arXiv:2611.11306v1 Announce Type: cross
Abstract: AI agents deployed on the open web are becoming more capable of performing actions that may breach contractual provisions and violate computer security laws. In this paper, we introduce ScrapeBench, the first agentic benchmark for empirically evaluating the legal compliance of AI agents with website scraping policies, namely terms of service (ToS) and robots.txt directives. Across widely used closed-weight and open-weight AI agents, we find that most agents exhibit low compliance rates (< 5%) when instructed to scrape websites in our sample of 1,626 popular websites that explicitly prohibit scraping. In addition, we observe that even where AI agents actively check the applicable ToS and robots.txt, they continue to exhibit low compliance rates. Conversely, in our sample of 269 websites that do not prohibit scraping, we observe that agents sometimes refuse to scrape despite it being lawful, such as Claude Opus 4.6 exhibiting an over-refusal rate of 98.5%. Our human baseline experiments (n = 180 participants) suggest that humans exhibit compliance rates comparable to AI agents but over-refuse at much higher rates.
