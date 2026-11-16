---
title: "Phosphene: LTX-2.5 and MiniMax H3 video, running locally with MLX on a Mac"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-17T02:38:18+08:00"
link: "https://discuss.huggingface.co/t/phosphene-ltx-2-5-and-minimax-h3-video-running-locally-with-mlx-on-a-mac/191949"
tags: ["Phosphene", "LTX-2.5", "MiniMax H3"]
---

# Phosphene: LTX-2.5 and MiniMax H3 video, running locally with MLX on a Mac

开发者开源Mac应用Phosphene，通过MLX在Apple Silicon本地运行LTX-2.5与MiniMax H3视频生成，并给出各机型的实测耗时。

[阅读原文](https://discuss.huggingface.co/t/phosphene-ltx-2-5-and-minimax-h3-video-running-locally-with-mlx-on-a-mac/191949)

## 内容

I build Phosphene, a free, open-source (MIT) Mac app that runs video, picture and music models locally on Apple Silicon. Sharing it here because I think the Mac side of these models is still under the radar.

**What runs, all through MLX in unified memory (no cloud, no API key, no NVIDIA card):**

* LTX-2.5: text or image to video, with sound generated in the same pass
* MiniMax H3: text or image to video, with sound
* MiniMax H3 Image: pictures up to 16 MP
* a song model with vocals

**Rough times for a 5-second LTX-2.5 clip with sound at 576p** (typical, from users who opted into anonymous stats):

* M5 Max: about 1.5 min
* M4 Max: about 3 min
* M4 Pro: about 6 min

MiniMax H3 at its best quality is slower, and I’d rather say so: on my M4 Max with 64 GB, 5 seconds took about 16 minutes. The pictures below are MiniMax H3 Image at 16 MP, about 9.5 minutes each on the same Mac.

**What it needs:** Apple Silicon with 16 GB at minimum; 48 to 64 GB is where video gets comfortable.

One question for MLX folks: where do you see memory peaks during video VAE decoding, and what do you do about them? We stream the decode, but I’d love to compare notes.

Code: [GitHub - mrbizarro/Phosphene: Phosphene is a free, open-source Mac app for making AI videos, pictures, speech and songs offline. Run LTX-2.5 and MiniMax H3 (Hailuo) locally on Apple Silicon: text-to-video and image-to-video with sound, lip-sync, character LoRA training. Mac app or Pinokio. No cloud, no API key, no NVIDIA GPU. Works with Claude Code, Codex and any MCP agent. · GitHub](https://github.com/mrbizarro/phosphene)

[![CONTACT_SHEET](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/f/2/f2c14af6b0e130be1bd34da810411d0206dfb116_2_690x429.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/f/2/f2c14af6b0e130be1bd34da810411d0206dfb116.jpeg "CONTACT_SHEET")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/phosphene-ltx-2-5-and-minimax-h3-video-running-locally-with-mlx-on-a-mac/191949)
