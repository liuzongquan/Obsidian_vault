---
title: "Same person, new scene — a FLUX.3 Image Klein Space"
source: "Hugging Face Forums"
category: "英文社区"
score: 66
published: "2026-11-30T21:07:45+08:00"
link: "https://discuss.huggingface.co/t/same-person-new-scene-a-flux-3-image-klein-space/192886"
tags: ["FLUX.3 Image Klein", "人物一致性", "多参考图"]
---

# Same person, new scene — a FLUX.3 Image Klein Space

开发者基于FLUX.3 Image Klein多参考图条件构建Space，上传照片即可在新场景保持人物身份，1024分辨率约10-15秒生成。

[阅读原文](https://discuss.huggingface.co/t/same-person-new-scene-a-flux-3-image-klein-space/192886)

## 内容

I built a Space for a simple job: upload one photo (optionally a second angle), pick a scene, and keep the same person. It uses native multi-reference conditioning on FLUX.3 Image Klein, with a locked identity-and-scene prompt. No extra identity LoRA.

Generation is about 10–15 seconds at 1024 on a warm ZeroGPU worker, plus queue time.

Try it here: [Same person, new scene - a Hugging Face Space by pandacooming](https://huggingface.co/spaces/pandacooming/same-person-new-scene)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/same-person-new-scene-a-flux-3-image-klein-space/192886)
