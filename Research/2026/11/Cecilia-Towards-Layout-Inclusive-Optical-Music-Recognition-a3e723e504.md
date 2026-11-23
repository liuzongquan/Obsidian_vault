---
title: "Cecilia: Towards Layout-Inclusive Optical Music Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27465"
tags: ["Cecilia", "乐谱识别", "MusicXML"]
---

# Cecilia: Towards Layout-Inclusive Optical Music Recognition

提出Cecilia紧凑乐谱表示与Cecilia-OMR，保留音乐内容、歌词和版面信息。

[阅读原文](https://arxiv.org/abs/2611.27465)

## 内容

arXiv:2611.27465v1 Announce Type: cross
Abstract: Reconstructing an editable music score requires musical events, sung text and the instructions that organise them on the page. Existing recognition targets often omit part of this information, while direct MusicXML prediction repeats substantial structural markup. We introduce Cecilia, a compact representation of canonicalised MusicXML that retains musical content, lyric attachments and layout instructions. Cecilia-OMR predicts this representation through metadata and measure-bounded music segments from shared visual memory. A learned count head determines the number of output segments. Across paired complete scores under a common tokeniser, the ratio of mean MusicXML to Cecilia sequence lengths is 27.73. Cecilia-OMR outperforms Legato 2 on Camera String Quartets and both Lieder conditions, with a four-condition OpenScore macro normalised edit distance of 0.2232 against 0.2998. Separate evaluations of lyrics, notation trees and rendered layout reveal complementary aspects of reconstruction and quantify the contribution of layout instructions. Training-stage, reward and candidate-selection studies further examine how recognition changes across model adaptation and decoding.
