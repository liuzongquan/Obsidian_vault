---
title: "Pixel & Toon Studio – 100% client-side AI photo stylizer & face-contour privacy editor (WebGPU/ONNX)"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-21T10:14:34+08:00"
link: "https://discuss.huggingface.co/t/pixel-toon-studio-100-client-side-ai-photo-stylizer-face-contour-privacy-editor-webgpu-onnx/192252"
tags: ["Pixel Toon Studio", "WebGPU", "ONNX本地推理"]
---

# Pixel & Toon Studio – 100% client-side AI photo stylizer & face-contour privacy editor (WebGPU/ONNX)

开源浏览器端图像编辑工具，用6个本地ONNX模型实现超分、去噪与人脸遮罩。

[阅读原文](https://discuss.huggingface.co/t/pixel-toon-studio-100-client-side-ai-photo-stylizer-face-contour-privacy-editor-webgpu-onnx/192252)

## 内容

Hi everyone! I built **Pixel & Toon Studio**, an open-source, 100% client-side creative photo editor and privacy masking studio running **6 local ONNX models** concurrently in the browser via WebGPU / WASM SIMD and parallel Web Workers.

* **Try it live on Hugging Face Spaces:** [Pixel Toon Studio - a Hugging Face Space by feihanwen](https://huggingface.co/spaces/feihanwen/pixel-toon-studio)
* **GitHub Source (MIT):** [GitHub - feihanwen/pixel-toon-studio: On-device photo editor for Mac & web: 8 art styles, 4 AI neural super-res/denoise models, 28 polaroid frames, EXIF cards, HEIC support & offline PNG export. Zero uploads, zero API keys. · GitHub](https://github.com/feihanwen/pixel-toon-studio)

### Key Features & Engineering Highlights

* **Zero Cloud Uploads & Offline-First:** All models (~41 MB total) are cached locally in IndexedDB / Cache Storage. Everything runs on your device—no accounts, no servers, and works completely offline.
* **6 Local ONNX Models Orchestrated in Web Workers:**
  + 4 neural super-resolution & edge-preserving denoise models (`liveaction-span-x2`, `omnisr-x2`, `realesr-anime-x2`, `nafnet-denoise`) using `768px` halo-padded tiled rendering to support up to 24 MP exports without browser OOM.
  + Facial skin segmentation (`face-seg-multiclass`) for AI face-contour privacy mosaic snapping.
  + Neural line-art extraction (`pencil-lineart`) alongside 8 art styles and 28 customizable Polaroid/EXIF frames.
* **Built-in Privacy Protection:** Automatically strips EXIF and GPS location metadata upon export.

Feedback, bug reports, and ideas are very welcome!

Before:

[![IMG_2260.HEIC](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/0/3/03ac6d99658f401a5f5454c237e1229ebea81bd2_2_375x499.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/0/3/03ac6d99658f401a5f5454c237e1229ebea81bd2.jpeg "IMG_2260.HEIC")

After:

[![IMG_7841.PNG](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/e/3/e332bc29ec17703c8526b782310f7e520ff6d8de_2_375x500.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/e/3/e332bc29ec17703c8526b782310f7e520ff6d8de.jpeg "IMG_7841.PNG")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/pixel-toon-studio-100-client-side-ai-photo-stylizer-face-contour-privacy-editor-webgpu-onnx/192252)
