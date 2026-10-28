---
title: "A city-run chatbot told businesses it was fine to break the law"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-10-29T04:33:28+08:00"
link: "https://discuss.huggingface.co/t/a-city-run-chatbot-told-businesses-it-was-fine-to-break-the-law/191157"
tags: ["政务聊天机器人", "法律错误"]
---

# A city-run chatbot told businesses it was fine to break the law

The Markup 报道某市政府运营的聊天机器人就小费和住房法给出错误答复，帖子建议用领域评测集与硬规则校验防范。

[阅读原文](https://discuss.huggingface.co/t/a-city-run-chatbot-told-businesses-it-was-fine-to-break-the-law/191157)

## 内容

The Markup found it said an employer could take a cut of workers’ tips. It also claimed landlords could discriminate based on source of income. Both answers were wrong.

The bot carried a disclaimer telling users to double-check answers and not to treat them as professional advice. Disclaimers don’t fix wrong answers.

What would have caught it:  
→ A domain eval set built from the actual laws it was supposed to explain  
→ Code checks for hard facts (tip rules, cash acceptance, housing law)  
→ Expert-reviewed “must never say” cases

Who signs off on your domain eval set? ![:backhand_index_pointing_down:](https://emoji.discourse-cdn.com/apple/backhand_index_pointing_down.png?v=15 ":backhand_index_pointing_down:")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/a-city-run-chatbot-told-businesses-it-was-fine-to-break-the-law/191157)
