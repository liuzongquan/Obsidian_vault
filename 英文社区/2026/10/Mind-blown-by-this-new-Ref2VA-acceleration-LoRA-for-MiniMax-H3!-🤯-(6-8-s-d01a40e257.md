---
title: "Mind-blown by this new Ref2VA acceleration LoRA for MiniMax-H3! 🤯 (6-8 steps, better quality than 40-step teacher)"
source: "Hugging Face Forums"
category: "英文社区"
score: 82
published: "2026-10-26T00:46:29+08:00"
link: "https://discuss.huggingface.co/t/mind-blown-by-this-new-ref2va-acceleration-lora-for-minimax-h3-6-8-steps-better-quality-than-40-step-teacher/191003"
tags: ["MiniMax-H3", "加速LoRA", "Ref2VA"]
---

# Mind-blown by this new Ref2VA acceleration LoRA for MiniMax-H3! 🤯 (6-8 steps, better quality than 40-step teacher)

作者发布MiniMax-H3参考生成视频加速LoRA，采样从40步降至6-8步，称速度提升约5倍且画质不降。

[阅读原文](https://discuss.huggingface.co/t/mind-blown-by-this-new-ref2va-acceleration-lora-for-minimax-h3-6-8-steps-better-quality-than-40-step-teacher/191003)

## 内容

Hey everyone,

I’ve been testing the MiniMax-H3 Ref2VA workflow with the new acceleration LoRA (PTD + RefAsymOPD), which cuts steps from 40 down to 6–8 while surprisingly improving quality and realism.

You can find the model weights and custom nodes here: **[taobao-content-ai/MiniMax-H3-PTD-RefAsymOPD-LoRAs](https://huggingface.co/taobao-content-ai/MiniMax-H3-PTD-RefAsymOPD-LoRAs)**

**![:magnifying_glass_tilted_left:](https://emoji.discourse-cdn.com/apple/magnifying_glass_tilted_left.png?v=15 ":magnifying_glass_tilted_left:") Why it stands out**

Unlike typical distillation methods that sacrifice quality for speed, RefAsymOPD is optimized for reference-to-video, reducing background blur and AI artifacts. The sharpness and background plausibility at just 6–8 steps are incredible, feeling way less “plastic” than expected.

**![:high_voltage:](https://emoji.discourse-cdn.com/apple/high_voltage.png?v=15 ":high_voltage:") Available Variants & Usage**

* **8-Step:** Max quality and stability.
* **6-Step:** Max speed, matching baseline quality.

It is a drop-in replacement compatible with both **Diffusers** and **ComfyUI**. If you already have your MiniMax-H3 environment set up, you just need to swap the checkpoint file name.

Getting a 5x speedup while maintaining (or even improving) full-quality results feels like pure magic. Highly recommended for open-source devs! ![:tada:](https://emoji.discourse-cdn.com/apple/tada.png?v=15 ":tada:")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/mind-blown-by-this-new-ref2va-acceleration-lora-for-minimax-h3-6-8-steps-better-quality-than-40-step-teacher/191003)
