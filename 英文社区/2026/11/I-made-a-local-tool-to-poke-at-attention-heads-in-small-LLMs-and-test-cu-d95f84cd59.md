---
title: "I made a local tool to poke at attention heads in small LLMs and test cutting them"
source: "Hugging Face Forums"
category: "英文社区"
score: 73
published: "2026-11-23T03:46:44+08:00"
link: "https://discuss.huggingface.co/t/i-made-a-local-tool-to-poke-at-attention-heads-in-small-llms-and-test-cutting-them/192378"
tags: ["Neshter", "注意力头", "剪枝验证"]
---

# I made a local tool to poke at attention heads in small LLMs and test cutting them

开发者发布本地工具 Neshter，可视化并测量小模型注意力头作用，用置换检验验证剪枝效果。

[阅读原文](https://discuss.huggingface.co/t/i-made-a-local-tool-to-poke-at-attention-heads-in-small-llms-and-test-cutting-them/192378)

## 内容

I got tired of writing one-off scripts every time I wanted to see what individual attention heads in a small local model were doing, so I put together a local tool called Neshter (Apache-2.0, runs completely offline on 127.0.0.1).

The main thing I wanted was a real check before trusting a cut. A head that looks bright on an activity map often barely changes anything when you zero it out. So when you pick heads, it measures the KL change against 30 random head sets from the same layers and gives you a permutation p-value before you add them to the cut list.

In the GIF, it loads Qwen2.5-0.5B-Instruct on CPU for “The capital of France is”, picks the two strongest heads on the last token (L21·H6 and L23·H1), and measures them against random heads (the probability of " Paris" drops from 30% to 25%, p = 0.025). Then it switches to the 3D tower view and the 3D connection graph, and cuts a single connection to see the actual effect.

It also has a behavior-finder mode (positive/negative prompt pairs), logit lens, side-by-side comparison, safetensors export, experimental llama.cpp GGUF / Ollama export, and an offline Android build using llama.cpp (source only, no APK).

Still v0.2 and a one-person project: mostly tested on SmolLM2-135M, Qwen2.5-0.5B, and GGUF Q8\_0 on Windows and Linux CPU. Gemma2 is only tested on tiny random weights so far, macOS is untested, and GGUF export is still rough.

Repo: [GitHub - ErdemWilkinson/neshter: See what each attention head of a local language model does, then measure it and cut it. Runs fully on your machine. Tested on Windows and Linux; macOS untested. · GitHub](https://github.com/ErdemWilkinson/neshter)

To run it:  
git clone [GitHub - ErdemWilkinson/neshter: See what each attention head of a local language model does, then measure it and cut it. Runs fully on your machine. Tested on Windows and Linux; macOS untested. · GitHub](https://github.com/ErdemWilkinson/neshter.git)  
cd neshter  
uv run --frozen neshter

If anyone else messes with head ablation or abliteration on small local models, I’d be interested to hear what baselines you use — especially for direction cuts, since my current isotropic random direction baseline is pretty weak.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/i-made-a-local-tool-to-poke-at-attention-heads-in-small-llms-and-test-cutting-them/192378)
