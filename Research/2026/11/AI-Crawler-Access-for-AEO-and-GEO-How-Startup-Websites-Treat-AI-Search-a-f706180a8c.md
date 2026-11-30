---
title: "AI Crawler Access for AEO and GEO: How Startup Websites Treat AI Search and AI Training Crawlers in robots.txt"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36714"
tags: ["robots.txt", "AI爬虫", "AEO/GEO"]
---

# AI Crawler Access for AEO and GEO: How Startup Websites Treat AI Search and AI Training Crawlers in robots.txt

抽样600家创业公司robots.txt，发现仅0.5%屏蔽AI搜索爬虫，3.2%屏蔽训练爬虫。

[阅读原文](https://arxiv.org/abs/2611.36714)

## 内容

arXiv:2611.36714v1 Announce Type: cross
Abstract: AI search crawlers are rarely blocked in the robots.txt files of startup websites, and AI training crawlers are blocked more often, mostly by name. For answer engine optimization (AEO) and generative engine optimization (GEO), robots.txt is the file where a website tells AI crawlers whether they may read it. The major AI vendors now publish separate crawler names for search (for example OAI-SearchBot), for fetching a page at a user's request, and for collecting training data (for example GPTBot). Under a method fixed before data collection, we drew a stratified random sample of 600 websites of Y Combinator-backed B2B, fintech and developer-tool companies and read the robots.txt file of each main host on 7 October 2026, resolving the rule that applies to 22 crawler tokens on six common paths with an RFC 9309 parser. Of the 569 sites that gave a readable answer, 102 (17.9 percent; 95 percent interval 15.0 to 21.3) name at least one AI crawler and 467 (82.1 percent; 78.7 to 85.0) name none. Three of the 569 (0.5 percent; 0.2 to 1.5) block an AI search crawler, all three in the ambiguous category of our locked rules, and no site blocks an AI search crawler while leaving every AI training crawler open (0 of 569; 0.0 to 0.7). Eighteen of the 569 (3.2 percent; 2.0 to 4.9) block at least one AI training crawler, and in 15 of those 18 the file names the blocked crawler. Fifteen of the 569 (2.6 percent; 1.6 to 4.3) block an AI training crawler while leaving every AI search crawler open. robots.txt states a request, not an access control, and we do not measure crawler behaviour. The results describe young, venture-backed companies and do not generalize to publishers or to the web at large. We release the per-site dataset without site identities.
