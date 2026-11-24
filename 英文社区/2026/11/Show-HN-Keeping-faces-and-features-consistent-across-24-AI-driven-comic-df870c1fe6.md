---
title: "Show HN: Keeping faces and features consistent across 24 AI-driven comic pages"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 68
published: "2026-11-25T01:53:53+08:00"
link: "https://news.ycombinator.com/item?id=50631791"
tags: ["joonoo.art", "AI漫画", "角色一致"]
---

# Show HN: Keeping faces and features consistent across 24 AI-driven comic pages

开发者推出将照片转为AI漫画书的服务joonoo.art，称借助Claude Code自动化视觉测试改善跨页角色一致性。

[阅读原文](https://news.ycombinator.com/item?id=50631791)

## 内容

joonoo.art turns one photo into a comic book (or picture book) starring the people in it. Upload a photo of up to four people, say who's who, pick a story or write your own, choose a style, and in under a minute you see the cover and the story. The preview is free with no account. You pay only if you want the full book: starts at $4.99 for a PDF, or about $25 printed before shipping.

Hi HN, I'm Saro, a granddad and CTO (formerly chief architect of Fidelity NetBenefits, and head of engineering at IDEMIA for TSA PreCheck).

Reading picture books with my granddaughter last summer, I had the inspiration. I wanted her to be the hero of one.

I launched it in August 2025 and got some orders and happy customers, but I held back on promoting it. The hard part was keeping the same face on every page. The models would hallucinate extra fingers or a different child halfway through, and vision models couldn't reliably catch it. Testing was almost entirely manual, so every small change took days.

What changed in 2026 is that Claude Code got good at writing and running test plans, and its built-in browser can now do much of the visual QA on the artwork. It continues to be challenging to make sure that people's body types, facial features, and costumes remain consistent to the story and the book, but with the ability to do testing on a large scale, I have been able to improve the quality sufficiently to please most of the audience.

I am beyond excited to see what parents and grandparents are creating for their kids - from superboys to dragon-riding to dollhouses that come alive, these kids have wonderful surprises waiting for them under the tree. Even grown-ups seem to be having fun with it.

AI art raises fair questions. We label every book as AI-made and never imitate living artists, and I've written about what we owe artists and authors: joonoo.art/blog/what-we-owe-artists-and-authors

The question I'd most like this crowd's view on: how would you test image consistency at scale - when there are demands in so many different directions that could not have been anticipated or tested? Particularly when you're supporting many languages and selling in many countries?

---

Comments URL: <https://news.ycombinator.com/item?id=50631791>

Points: 1

# Comments: 1
