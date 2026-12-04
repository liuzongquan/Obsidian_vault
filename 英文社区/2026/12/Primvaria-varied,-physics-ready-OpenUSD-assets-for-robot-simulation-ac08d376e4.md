---
title: "Primvaria: varied, physics-ready OpenUSD assets for robot simulation"
source: "Hugging Face Forums"
category: "英文社区"
score: 75
published: "2026-12-04T22:56:22+08:00"
link: "https://discuss.huggingface.co/t/primvaria-varied-physics-ready-openusd-assets-for-robot-simulation/193108"
tags: ["Primvaria", "OpenUSD", "机器人仿真"]
---

# Primvaria: varied, physics-ready OpenUSD assets for robot simulation

开源项目Primvaria生成带物理参数的OpenUSD仿真资产，覆盖电缆、紧固件、布料与颗粒物。

[阅读原文](https://discuss.huggingface.co/t/primvaria-varied-physics-ready-openusd-assets-for-robot-simulation/193108)

## 内容

Primvaria is an open-source (MIT) generator of simulation assets for the objects robots find hardest to handle: cables with their connectors, ISO fasteners, cloth and granular materials.

[![One cable of each Filaire preset](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/0/2/0218d4766253bbe60b01cf790bd6190a4b6f7778_2_690x345.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/0/2/0218d4766253bbe60b01cf790bd6190a4b6f7778.jpeg "One cable of each Filaire preset")

Every file is a different instance: sizes, stiffness, friction and wear are drawn within published tolerances, and the drawn values ship with the asset as ground truth, useful for robustness testing and domain randomization. The files are OpenUSD with physics, checked on CPU in MuJoCo, Newton and Blender.

Try it in your browser, no install: [Google Colab](https://colab.research.google.com/github/drscaon/primvaria/blob/main/notebooks/try_primvaria.ipynb)  
Everything else (the four generators, engine results, code) is on <https://primvaria.com>

Suggestions of new assets are welcome: which objects are missing from your simulations or datasets?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/primvaria-varied-physics-ready-openusd-assets-for-robot-simulation/193108)
