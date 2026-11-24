---
title: "Every IVUS Frame in Its Place: A Zero-Install Browser Tool for Registering Intravascular Ultrasound to the Coronary Angiogram, and a Path to Angiography-Only Plaque Imaging"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28089"
tags: ["IVUS配准", "浏览器工具", "冠状动脉"]
---

# Every IVUS Frame in Its Place: A Zero-Install Browser Tool for Registering Intravascular Ultrasound to the Coronary Angiogram, and a Path to Angiography-Only Plaque Imaging

发布零安装浏览器工具，将IVUS帧半自动配准到冠状动脉造影并导出帧级训练记录。

[阅读原文](https://arxiv.org/abs/2611.28089)

## 内容

arXiv:2611.28089v1 Announce Type: cross
Abstract: Intravascular ultrasound (IVUS) shows plaque composition, calcium and stent apposition that the coronary angiogram cannot, but relating each IVUS cross-section to its position on the angiogram is still largely done in the operator's head. Commercial co-registration is tied to vendor consoles and to set-up at acquisition, so archived angiograms and pullbacks cannot be co-registered, and paired data for training AI models remain scarce. We present a semi-automatic registration tool that runs entirely in a web browser, with no installation and no upload. The clinician picks a contrast-filled reference frame (aided by automatic contrast and cardiac-phase analysis), selects or traces the vessel centerline (aided by Frangi vesselness and minimal paths), and pins the pullback ends and visible landmarks; a monotone piecewise-linear map then places every IVUS frame on the vessel, and each case exports as a frame-level training record. The original Python analysis runs unchanged in WebAssembly and videos are decoded frame-accurately with WebCodecs. On 6 angiographic runs the in-browser analysis was bit-identical to the server pipeline on identical frames; browser decoding differed by at most 2 grey levels, suggested reference frames agreed in all runs and the default automatic centerline in 4 of 6. A 546-frame pullback decoded in 5.3 s. On 36 phantoms with known ground truth, the clinician-guided trace stayed inside the lumen along 87-99% of the vessel, whereas the fully automatic centerline fell from 83% to 0% as noise rose and contrast fell. In a registered Left Main case, one side-branch landmark moved mid-pullback positions by 17.5% of the segment. We map where AI can enter each step, up to predicting a virtual IVUS from the angiogram alone, and make the tool freely available online with a one-click demo.
