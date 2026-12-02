---
title: "I tried turning Qwen3-0.6B into a PLM"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-12-02T18:15:05+08:00"
link: "https://discuss.huggingface.co/t/i-tried-turning-qwen3-0-6b-into-a-plm/192973"
tags: ["Qwen3-0.6B", "PLM", "并行解码"]
---

# I tried turning Qwen3-0.6B into a PLM

开发者将Qwen3-0.6B改造为并行语言模型，每次解码预测两个token，困惑度上升约4.4%。

[阅读原文](https://discuss.huggingface.co/t/i-tried-turning-qwen3-0-6b-into-a-plm/192973)

## 内容

I’ve been experimenting with parallel language models and wanted to see if I could convert an existing model on my RTX 3070 instead of training one from scratch.

I’ve got it predicting two tokens per decoder call, although the second token isn’t reliable yet. The original model’s perplexity only increased by around 4.4% on a small evaluation set.

Still very experimental, but I thought it was worth sharing. No proven speedup yet.

[huggingface.co](https://huggingface.co/luvette/Qwen3-0.6B-PLM-Research-Preview)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/c/8/c8b4ef2cd6dc5bfa124a8567c5126d832a36c92b_2_690x372.png)

### [luvette/Qwen3-0.6B-PLM-Research-Preview · Hugging Face](https://huggingface.co/luvette/Qwen3-0.6B-PLM-Research-Preview)

Machine learning model. Download, explore files and run it on Hugging Face.

Curious to see what people think!

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/i-tried-turning-qwen3-0-6b-into-a-plm/192973)
