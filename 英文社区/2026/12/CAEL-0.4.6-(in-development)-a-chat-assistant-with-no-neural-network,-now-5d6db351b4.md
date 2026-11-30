---
title: "CAEL 0.4.6 (in development): a chat assistant with no neural network, now with a general statement reader"
source: "Hugging Face Forums"
category: "英文社区"
score: 66
published: "2026-12-01T05:59:08+08:00"
link: "https://discuss.huggingface.co/t/cael-0-4-6-in-development-a-chat-assistant-with-no-neural-network-now-with-a-general-statement-reader/192901"
tags: ["CAEL", "无神经网络", "ARC-AGI-1"]
---

# CAEL 0.4.6 (in development): a chat assistant with no neural network, now with a general statement reader

开发者介绍基于规则与检索、无神经网络的对话助手 CAEL 0.4.6，称在 ARC-AGI-1 得 106/400。

[阅读原文](https://discuss.huggingface.co/t/cael-0-4-6-in-development-a-chat-assistant-with-no-neural-network-now-with-a-general-statement-reader/192901)

## 内容

Hi all,

I’ve been building **CAEL**, a chat and reasoning assistant that has **no neural network**: no transformer, no embeddings model, no gradient training. Its answers come from hand-written rules, exact solvers and search, small fitted tables and classic retrieval (BM25F). It runs on a CPU, and a chat turn usually takes under a second offline.

The infographic shows how 0.4.6 answers a message:

1. **Exact skills** try first: math, logic, stories, chess, astronomy and more. A skill answers only when it understands the whole message, which is why adding a new one rarely breaks an old one.
2. A **context join** retries a vague follow-up together with what you said earlier.
3. An **agent team** of fixed desks follows: think, reason, coach, solve, retrieve, research, then a critic and an editor check the result.
4. **New in 0.4.6: a general statement reader.** It reads statements like “My son wants a phone… He is 10.” into a frame (event, who, feeling, plans). If it can read the situation, it replaces a weak reply with a specific one.
5. **New: confidence labels on every reply.** The labels are verified, sourced, inferred, guessed and not answered, so you always know how much to trust an answer. When nothing really understood the message, CAEL says so instead of guessing.

**Also new in 0.4.6:**

* “Show your work” mode.
* Take-backs in the chess engine.

**Other parts:**

* Astronomy tools that track CAEL’s own asteroid submissions to the Minor Planet Center.
* An ARC grid-puzzle solver. It scores 106/400 on the ARC-AGI-1 evaluation set. I only measure on the eval set and never study its tasks, and I’ve looked at the score 19 times in total.

**What it doesn’t do well yet:** chat coverage is still hand-written, so new kinds of everyday statements often get a generic reply. That’s what I’m working on now.

0.4.6 is still in development and will be released soon. 0.4.5 is available now:

* Hugging Face: [CAEL - A chat assistant with no neural network - a vynly Collection](https://huggingface.co/collections/vynly/cael-a-chat-assistant-with-no-neural-network)
* GitHub: [GitHub - Vovala14/CAEL: A chat assistant with no neural network: cellular automata, rules and retrieval, on CPU · GitHub](https://github.com/Vovala14/CAEL)

I’d be glad to hear feedback, especially from anyone who has worked on rule-based or symbolic dialogue systems.

---

[![ARCHITECTURE_0_4_6](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/8/6/86aeedcb2561fbb1712adeb05f7a54b0e7bd35c7_2_666x500.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/8/6/86aeedcb2561fbb1712adeb05f7a54b0e7bd35c7.jpeg "ARCHITECTURE_0_4_6")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/cael-0-4-6-in-development-a-chat-assistant-with-no-neural-network-now-with-a-general-statement-reader/192901)
