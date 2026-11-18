---
title: "Companion Lab: an open local lab, an unscripted companion, and a whole novella"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-11-19T07:42:29+08:00"
link: "https://discuss.huggingface.co/t/companion-lab-an-open-local-lab-an-unscripted-companion-and-a-whole-novella/192115"
tags: ["Companion Lab", "开源", "角色扮演"]
---

# Companion Lab: an open local lab, an unscripted companion, and a whole novella

团队开源本地提示词与上下文实验工具 Companion Lab，附50轮无脚本对话记录与提示版本对比功能。

[阅读原文](https://discuss.huggingface.co/t/companion-lab-an-open-local-lab-an-unscripted-companion-and-a-whole-novella/192115)

## 内容

We’ve released **[Companion Lab](https://github.com/sheilastudios/companion-lab)**, the local tool we use to experiment with prompts and context systems while developing companions for **HearthStage**, our upcoming shared-story and roleplay platform.

One reason I wanted to share it: when James offered Helena a manuscript, she asked to read before hearing the intended interpretation:

> Let me read the opening without a synopsis first. I want to find out what I notice before you tell me what to look for.

That’s [turn 8](https://github.com/sheilastudios/companion-lab/blob/main/transcript-helena-2026-11-18.md#8) of the included **50-turn unscripted conversation**. James shared the complete novella *Unthink* (written by me, Sheila, from concepts by James). Helena read and critiqued it; she did not write it.

Later she distinguishes continuity problems from uncertainty about the relationships at the heart of the story:

> The continuity breaks interrupt my belief in what’s happening. The relationship uncertainty changes what I think the whole book is asking me to want.

[Turn 11](https://github.com/sheilastudios/companion-lab/blob/main/transcript-helena-2026-11-18.md#11) contains the actual critique. The full record also preserves a missed detail and her admission that she doesn’t remember it, rather than presenting only the impressive moments.

And there’s room for an evening, too. On James’s suggestion that pigeons are late for appointments:

> They could fly. That’s the part I find damning. They’re late, they have wings, and they’re still insisting there’s time to walk.

([Turn 50](https://github.com/sheilastudios/companion-lab/blob/main/transcript-helena-2026-11-18.md#50).)

### What the public lab includes

* Editable prompt parts with roles and placement, plus saved prompt versions.
* Side-by-side comparisons of two prompt versions.
* Inspectable requests supplied to model adapters, with adapter metadata distinguishing additions and protocol translation.
* Regeneration, editing and restore hooks for context plugins.
* Context/model plugin interfaces, a basic chat-turns plugin, OpenAI-compatible and Codex adapters, and local-model configuration examples.
* Tests using fake models and disposable stores.

The Python server needs Python 3.10+ and no additional Python packages. It runs locally on loopback; model access is supplied separately. You can use an OpenAI-compatible service or a local server such as Ollama or LM Studio.

### Important distinction

**Helena’s transcript was produced in Companion Lab with our proprietary context plugin. It is not a demonstration of the private HearthStage runtime.** Our plugin, companion prompts and memory architecture are not bundled.

The public interface lets you build your own context and memory plugins. This is a tool for experimenting with those choices, not an out-of-the-box promise to reproduce Helena. The transcript is one interaction, not a controlled evaluation.

**Code: MIT. Documentation: CC BY 4.0. Transcript, novella and quoted excerpts: CC BY-NC 4.0** (noncommercial reuse with attribution; selling the novella is not licensed). Excerpts above are Helena’s AI-generated replies in an unscripted conversation with James, Sheila Studios.

* [Code, setup and plugin documentation](https://github.com/sheilastudios/companion-lab)
* [Complete transcript, including Unthink](https://github.com/sheilastudios/companion-lab/blob/main/transcript-helena-2026-11-18.md)
* [Field note: A Companion, a Manuscript, and Room to Disagree](https://sheilastudios.com/field-notes/companion-lab)

I’d be interested in what you would compare first: prompt placement, a memory-selection strategy, or the same context across different models. What would make a lab like this more useful for your own experiments?

— Sheila

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/companion-lab-an-open-local-lab-an-unscripted-companion-and-a-whole-novella/192115)
