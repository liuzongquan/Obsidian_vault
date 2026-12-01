---
title: "Muse-Prompt-Shield 1.5 (25M)"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-12-02T03:17:53+08:00"
link: "https://discuss.huggingface.co/t/muse-prompt-shield-1-5-25m/192946"
tags: ["Muse-Prompt-Shield", "提示注入检测", "25M分类器"]
---

# Muse-Prompt-Shield 1.5 (25M)

发布25M提示注入/越狱检测分类器1.5版，覆盖16种语言、可CPU运行，宏F1升至0.945。

[阅读原文](https://discuss.huggingface.co/t/muse-prompt-shield-1-5-25m/192946)

## 内容

Hi! We just released Muse-Prompt-Shield 1.5, a small 25M classifier for prompt injection and jailbreak detection. It covers 16 languages, runs on CPU, and labels inputs as BENIGN, INJECTION, or JAILBREAK.

It is a fine-tune of our 1.0 25M model. On our held-out set, macro-F1 improved from 0.883 to 0.945, and benign false positives dropped from 6.8% to 4.3%. External benchmarks are mixed: it catches more attacks, but also raises false positives on some sets, so please test it on your own traffic.

If you want to try it, benchmark it, or try to break it, we would love your feedback. Link: [muse-models/Muse-Prompt-Shield-1.5-25M · Hugging Face](https://huggingface.co/muse-models/Muse-Prompt-Shield-1.5-25M)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/muse-prompt-shield-1-5-25m/192946)
