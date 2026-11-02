---
title: "Introducing AudioLens for VS Code: A Brand New Audio Analysis Tool for Audio AI Engineers"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-11-02T10:42:22+08:00"
link: "https://discuss.huggingface.co/t/introducing-audiolens-for-vs-code-a-brand-new-audio-analysis-tool-for-audio-ai-engineers/191319"
tags: ["AudioLens", "VS Code", "音频频谱"]
---

# Introducing AudioLens for VS Code: A Brand New Audio Analysis Tool for Audio AI Engineers

开发者发布 VS Code 插件 AudioLens，支持多声道波形与 STFT 频谱查看、区间播放和 RMS 等测量。

[阅读原文](https://discuss.huggingface.co/t/introducing-audiolens-for-vs-code-a-brand-new-audio-analysis-tool-for-audio-ai-engineers/191319)

## 内容

Hey guys! ![:waving_hand:](https://emoji.discourse-cdn.com/apple/waving_hand.png?v=16 ":waving_hand:")

I’m Simon, and I made AudioLens for my own audio workflow in VS Code.

I had been using audio-preview, but I found its spectrogram and analysis tools awkward to work with. At the time, I could only inspect one channel, which got in the way when I wanted to look at multichannel audio.

So I decided to make something that felt more natural to use: open a sample beside my code, listen to it, look at each channel’s waveform and spectrogram, and take a closer look at any part that needs it.

### Listen and see what’s going on

Each channel gets its own track. You can switch between a waveform, a spectrogram, or both on the same timeline. Mute or solo a channel when you want to hear it on its own.

![Per-channel waveform and spectrogram views](https://us1.discourse-cdn.com/hellohellohello/original/3X/f/f/ff30750d553627fc8de9244d0e9c817a82f8384a.gif)

The spectrogram uses STFT analysis, with controls for FFT size, window function and frequency scale.

### Check just the bit you care about

Drag across the waveform or spectrogram to select a short interval, then play just that bit. The selection panel shows measurements such as RMS, peak and clipping ratio for the active channel.

You can also right-click to save the selected interval as a WAV file when you need a smaller sample to work with.

![Selection playback and measurements](https://us1.discourse-cdn.com/hellohellohello/original/3X/1/f/1ffe9396660ccacb2ad9f151e75471fde64c0c28.gif)

### Open a sample from the file you’re already reading

When an audio path is sitting in a manifest, transcript or log, hover over it and use the AudioLens action to open it. The sample stays close to the code and text you’re working through.

![Open audio from an ordinary text file](https://us1.discourse-cdn.com/hellohellohello/original/3X/3/6/363a4e4e7f708df1689bb85a52ff1170ecbb48c9.gif)

It also opens PCM/RAW files with explicit format settings and RIFF/WAVE entries inside Kaldi archives. For Remote SSH workspaces, it reads the remote audio and transfers the data needed for local playback and visualization.

AudioLens is free and Apache-2.0 licensed. You don’t need a separate AudioLens account or a hosted audio-upload service.

[Install from the VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=simzhou.audiolens) · [Source and documentation](https://github.com/SimZhou/vscode-audiolens)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/introducing-audiolens-for-vs-code-a-brand-new-audio-analysis-tool-for-audio-ai-engineers/191319)
