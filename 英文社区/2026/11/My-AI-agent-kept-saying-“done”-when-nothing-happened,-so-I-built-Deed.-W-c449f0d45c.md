---
title: "My AI agent kept saying “done” when nothing happened, so I built Deed. Would love feedback"
source: "Hugging Face Forums"
category: "英文社区"
score: 66
published: "2026-11-12T15:21:10+08:00"
link: "https://discuss.huggingface.co/t/my-ai-agent-kept-saying-done-when-nothing-happened-so-i-built-deed-would-love-feedback/191766"
tags: ["Deed", "事实校验", "Agent可信度"]
---

# My AI agent kept saying “done” when nothing happened, so I built Deed. Would love feedback

开发者发布Deed，用真实系统回读校验Agent声称的动作，30万次模拟零误确认。

[阅读原文](https://discuss.huggingface.co/t/my-ai-agent-kept-saying-done-when-nothing-happened-so-i-built-deed-would-love-feedback/191766)

## 内容

Hi community ![:waving_hand:](https://emoji.discourse-cdn.com/apple/waving_hand.png?v=16 ":waving_hand:")

I see companies everywhere putting AI agents on every channel they have, and honestly it scares me a little. The agent can lie or fail while saying everything is fine, and checking it can be a huge effort. I think there should be an extra step that stops it based on evidence, before the chaos spreads.

That’s why I built Deed. The agent writes what it says it did, the real system writes the other side (the payment webhook, the database change, the customer’s confirmation), and nothing is a fact until both match. In doubt until proven. If something doesn’t match, everything that depended on it gets blocked, so the error doesn’t spread. In a simulated test with 300k actions it gave 0 false confirmations.

I’m Kerly, from Ecuador. I had never built something like this, and there were nights I felt it was too big for me. I built it for the Meta AI hackathon, for a small store that takes orders over chat.

What I’d love feedback on:

* Does the idea make sense to you, or is there a simpler way to solve this?
* If you use AI agents, would you trust something like this in production?
* What would you break first?

![:link:](https://emoji.discourse-cdn.com/apple/link.png?v=16 ":link:") Code: [GitHub - HackMet/deed-ledger: Agent claims become facts only after the effect is read back from the real system — idempotent, fail-closed, and auditable. A temporal fact memory gates downstream decisions, so cancellations stop what depended on them. · GitHub](http://github.com/HackMet/deed-ledger)  
![:link:](https://emoji.discourse-cdn.com/apple/link.png?v=16 ":link:") [deed – Meta Global AI Developer Hackathon – Cerebral Valley](https://cerebralvalley.ai/e/meta-ai-developer-hackathon/hackathon/gallery/4521)

[![image](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/9/8/98d8f87b3a8fa3937a95a8650545254f0b31b668_2_690x492.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/9/8/98d8f87b3a8fa3937a95a8650545254f0b31b668.jpeg "image")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/my-ai-agent-kept-saying-done-when-nothing-happened-so-i-built-deed-would-love-feedback/191766)
