---
title: "What she can do: meet ommaB"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-24T05:00:29+08:00"
link: "https://discuss.huggingface.co/t/what-she-can-do-meet-ommab/192423"
tags: ["ommaB", "神经渲染", "单卡训练"]
---

# What she can do: meet ommaB

作者在单张GPU上训练超小模型ommaB，按画面亮度实时绘制阴影，并公开演示。

[阅读原文](https://discuss.huggingface.co/t/what-she-can-do-meet-ommab/192423)

## 内容

We trained a tiny model on a single GPU. It learned to be lazy.

ommaB is the first model of Ruse, a family of neural rendering models for real-time realism. It looks at the brightness of a frame and paints shadow where the picture needs volume. It has very few parameters, and it was trained on one Radeon RX 9070 XT.

Some of what we found along the way:

* It never matched its teacher’s contrast. Playing it safe is the cheapest way to lower the error.
* Left alone, it decided darker is usually right, and quietly darkened every scene it saw.
* It can’t see the character, only brightness, so its shadow spills a little past the silhouette.

Ruse doesn’t live in pictures, it lives in frames. It’s made for whatever is moving on your screen: a browser tab, a regular video, a game. A single image on its own won’t change right away. Keep it moving and that’s when it starts to work.

You can drag across a real before and after, and look inside the first network layer by layer, here:

[huggingface.co](https://huggingface.co/spaces/kyuubyN/ruse-ommab-minilight)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/f/c/fc8637ee51bd2344b61c6f32831961fb44c4b017_2_690x372.png)

### [ommaB - a Hugging Face Space by kyuubyN](https://huggingface.co/spaces/kyuubyN/ruse-ommab-minilight)

A tiny network that paints shadow in real time

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/what-she-can-do-meet-ommab/192423)
