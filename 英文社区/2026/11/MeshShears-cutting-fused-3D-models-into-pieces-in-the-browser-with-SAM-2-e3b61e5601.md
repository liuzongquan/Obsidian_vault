---
title: "MeshShears: cutting fused 3D models into pieces in the browser with SAM 2.1"
source: "Hugging Face Forums"
category: "英文社区"
score: 68
published: "2026-11-27T00:53:23+08:00"
link: "https://discuss.huggingface.co/t/meshshears-cutting-fused-3d-models-into-pieces-in-the-browser-with-sam-2-1/192689"
tags: ["MeshShears", "SAM 2.1", "3D网格"]
---

# MeshShears: cutting fused 3D models into pieces in the browser with SAM 2.1

开发者发布浏览器工具 MeshShears，用 SAM 2.1 从40个角度渲染识别3D模型部件，实现纯前端切割粘连的3D网格。

[阅读原文](https://discuss.huggingface.co/t/meshshears-cutting-fused-3d-models-into-pieces-in-the-browser-with-sam-2-1/192689)

## 内容

I made MeshShears, a free browser tool that cuts a 3D model into separate pieces, mostly to get fused clothes off AI-generated characters. It’s a static Space: [MeshShears - a Hugging Face Space by Khelevaster](https://huggingface.co/spaces/Khelevaster/Meshshears)

You paint the faces you want to keep, and Fill follows colour edges and folds. The part that might interest people here is the piece finder. It renders the model from 40 angles, runs SAM 2.1 on the views with ONNX Runtime Web, and turns what it finds into suggested pieces on the mesh. Everything runs in the browser, so nothing is uploaded.

The piece finder isn’t as dependable as I’d like yet. Texture over-spray makes colour a poor guide, and someone suggested working one piece of clothing at a time, which I’m looking at.

I’m not a programmer and I built this with AI help. If you’ve paired SAM with 3D meshes, I’d like to hear what worked for you.

Code: [GitHub - khelevaster-ship-it/Meshshears: Paint a 3d model to cut it into pieces, in your browser · GitHub](https://github.com/khelevaster-ship-it/Meshshears)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/meshshears-cutting-fused-3d-models-into-pieces-in-the-browser-with-sam-2-1/192689)
