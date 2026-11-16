---
title: "TrueRelight: Directional & Physical Relighting LoRA for FLUX.3 Image Klein (16-step distilled, Open Weights + 280-Pair Dataset + Interactive Space)"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-11-16T21:39:12+08:00"
link: "https://discuss.huggingface.co/t/truerelight-directional-physical-relighting-lora-for-flux-3-image-klein-16-step-distilled-open-weights-280-pair-dataset-interactive-space/191946"
tags: ["TrueRelight", "FLUX.3", "重打光LoRA"]
---

# TrueRelight: Directional & Physical Relighting LoRA for FLUX.3 Image Klein (16-step distilled, Open Weights + 280-Pair Dataset + Interactive Space)

作者开源基于FLUX.3 Image Klein的重打光LoRA，用280对像素对齐数据训练，可反转光影方向并配套数据集与Space。

[阅读原文](https://discuss.huggingface.co/t/truerelight-directional-physical-relighting-lora-for-flux-3-image-klein-16-step-distilled-open-weights-280-pair-dataset-interactive-space/191946)

## 内容

Hi everyone! I just open-sourced **TrueRelight**, a physical & directional relighting LoRA trained on `black-forest-labs/flux-3-image-klein-base` and evaluated on the 16-step distilled `black-forest-labs/flux-3-image-klein`.

### Why TrueRelight?

Plain prompt-only relighting on distilled FLUX.3 Image Klein often behaves like a flat color wash (e.g., tinting existing shadows orange/yellow instead of reversing light direction). By training on **280 pixel-aligned `<ref_image_0>` pairs** (`rank=32`, `1024px`) and **popping `prompt_upsampler`** during 16-step inference, TrueRelight can:

* Physically **reverse light & shadow directions** (e.g. warm key from the right + cool fill on the left)
* Cleanly **remove harsh diagonal shadows** into soft diffused daylight
* Lock **subject identity & background details** (ocean waves, sky, brick seams) via explicit background anchoring

![TrueRelight Before/After Wipe Demo](https://us1.discourse-cdn.com/hellohellohello/original/3X/a/3/a3f4e3c0815f99ee5a81b6f649a5db5383893037.gif)

### Links

* **Interactive Before/After Slider Space (24/7):** [FLUX.3 Klein TrueRelight LoRA - a Hugging Face Space by pandacooming](https://huggingface.co/spaces/pandacooming/FLUX-3-Image-Klein-TrueRelight)
* **Model Weights (`pytorch_lora_weights.safetensors`, 160.7 MB):** [pandacooming/FLUX-3-Image-Klein-TrueRelight-LoRA · Hugging Face](https://huggingface.co/pandacooming/FLUX-3-Image-Klein-TrueRelight-LoRA)
* **Curated 280-Pair Dataset:** `https://huggingface.co/datasets/pandacooming/FLUX-3-Image-Klein-TrueRelight-Dataset`
* **16-Step Colab Notebook:** `https://huggingface.co/pandacooming/FLUX-3-Image-Klein-TrueRelight-LoRA/blob/main/FLUX_3_Klein_TrueRelight_Demo.ipynb`

### Quick Inference Note (`diffusers`)

Pop `prompt_upsampler` before running the 16-step pipeline so the `<ref_image_0>` grammar reaches the LoRA cleanly:

```
blocks = ModularPipeline.from_pretrained("black-forest-labs/flux-3-image-klein").blocks
blocks.sub_blocks.pop("prompt_upsampler", None)
pipe = blocks.init_pipeline("black-forest-labs/flux-3-image-klein")
```

(Also compatible with `flux-3-image-klein-comfy` at strength `0.8–1.0`, 16 steps, CFG 1.0, `euler`/`simple`, skipping the prompt upsampler.)

Would love feedback from anyone testing it on portraits, tricky shadows, or ComfyUI workflows!

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/truerelight-directional-physical-relighting-lora-for-flux-3-image-klein-16-step-distilled-open-weights-280-pair-dataset-interactive-space/191946)
