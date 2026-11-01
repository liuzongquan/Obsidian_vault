---
title: "How We Took Over ChatGPT Accounts"
source: "Simon Willison's Weblog"
category: "综合"
score: 76
published: "2026-11-01T07:15:22+08:00"
link: "https://simonwillison.net/2026/Oct/31/how-we-took-over-chatgpt-accounts/"
tags: ["ChatGPT", "沙箱逃逸", "漏洞赏金"]
---

# How We Took Over ChatGPT Accounts

Simon Willison 详述 Parameter Labs 用 MathLive 跨帧消息与 CSP 绕过劫持 ChatGPT 共享链接，OpenAI 修复并付 5000 美元。

[阅读原文](https://simonwillison.net/2026/Oct/31/how-we-took-over-chatgpt-accounts/)

## 内容

**[How We Took Over ChatGPT Accounts](https://www.parameter.ai/labs/we-found-a-gap-at-openai)**

Parameter Labs describe an exploit they found against ChatGPT's implementation of the artifacts pattern (OpenAI used to call this "Canvas" but it looks like the latest revision is called [HTML previews](https://help.openai.com/en/articles/20001246-working-with-writing-blocks-and-code-blocks-in-chatgpt)), where interactive custom HTML apps are displayed in a sandboxed iframe.

It's important that HTML in these stays tightly sandboxed to avoid untrusted code interacting with OpenAI APIs and accessing private data.

Parameter found quite a complex attack chain. OpenAI use the MathLive JavaScript library as part of their graph support, and that library includes [its own virtual keyboard](https://mathlive.io/mathfield/virtual-keyboard/), which can be triggered in the parent page via `postMessage()` from the sandboxed iframe.

That message receiving code uses `innerHTML`, so anything that sends a message can add custom HTML to the parent - and there was no mechanism to prevent other sandboxed frames, including HTML preview frames, from calling that method.

This meant untrusted code in an iframe could insert HTML, and while `innerHTML` doesn't directly execute script elements it could be used to inject a new iframe *without* sandbox restrictions.

OpenAI’s CSP rules blocked inline scripts entirely, and only allowed script loading from a handful of domains, but one of those was YouTube - and the YouTube oEmbed endpoint could be used to reflect JavaScript back in a way that executed it.

Once the attack had JavaScript execution on ChatGPT, it was trivial to fetch private user data from APIs and exfiltrate it via an image reference.

The end result: you could create a ChatGPT share URL which, when visited by another signed-in user, could exfiltrate their private data or take actions on their behalf.

OpenAI closed the hole and paid out a $5,000 bug bounty, which I think was a bit cheap for a vulnerability this serious.

Via [Hacker News](https://news.ycombinator.com/item?id=50314699)

Tags: [iframes](https://simonwillison.net/tags/iframes), [javascript](https://simonwillison.net/tags/javascript), [sandboxing](https://simonwillison.net/tags/sandboxing), [security](https://simonwillison.net/tags/security), [xss](https://simonwillison.net/tags/xss), [openai](https://simonwillison.net/tags/openai), [chatgpt](https://simonwillison.net/tags/chatgpt), [content-security-policy](https://simonwillison.net/tags/content-security-policy)
