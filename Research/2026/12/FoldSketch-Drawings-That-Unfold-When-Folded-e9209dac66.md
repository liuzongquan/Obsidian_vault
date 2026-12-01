---
title: "FoldSketch: Drawings That Unfold When Folded"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40159"
tags: ["FoldSketch", "折纸错觉", "SVG生成"]
---

# FoldSketch: Drawings That Unfold When Folded

提出FoldSketch，将提示与折痕转为单个SVG，使折叠前后都呈现可读图像，并引入FoldScore。

[阅读原文](https://arxiv.org/abs/2611.40159)

## 内容

arXiv:2611.40159v1 Announce Type: new
Abstract: Fold the owl in half and it becomes a lighthouse. For half a century the back page of MAD magazine ended this way, with a fold-in that Al Jaffee planned line by line so that the open page and the folded one each made sense. We ask whether a machine can draw one, and in a stricter form than his: Jaffee's fold hides the middle of the page, ours hides nothing, so every stroke stays in view and must earn its place in both pictures. A fold is a reflection about the crease, so the folded drawing is the flat drawing superimposed on its own mirror image. It piles ink up instead of rearranging it: the map is many-to-one, and the inverse-view denoising behind visual anagrams no longer applies. Sparse strokes are what make such illusions legible: the strokes of two layers pass between each other where two folded photographs mix at every pixel. FoldSketch takes a prompt per reading and a set of creases and returns one SVG with the folds that reveal each reading. A composable fold operator maps a set of strokes to strokes, so any sequence of creases is one map applied in turn. Shared-stroke distillation lets every stroke be shaped by each reading it takes part in, reading balance shifts weight towards the weaker reading, and a crease loss keeps the two layers of a fold from drawing over each other. FoldScore rates a sheet by its worst reading, so that a sheet counts only if every reading works. On 50 pairs of concepts, FoldSketch scores higher than every vector sketch method we compare with and level with a raster illusion method that inks 54% of the sheet where FoldSketch inks 6%.
