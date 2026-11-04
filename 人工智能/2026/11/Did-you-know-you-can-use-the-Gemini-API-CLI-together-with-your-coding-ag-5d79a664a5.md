---
title: "Did you know you can use the Gemini API CLI together with your coding agent to test multimodal featu..."
source: "Philipp Schmid(@_philschmid)"
category: "人工智能"
score: 66
published: "2026-11-05T01:54:57+08:00"
link: "https://x.com/_philschmid/status/2118039309534072849"
tags: ["Gemini API CLI", "多模态测试", "Playwright"]
---

# Did you know you can use the Gemini API CLI together with your coding agent to test multimodal featu...

博主分享用Gemini API CLI配合编码Agent，在无实体麦克风下端到端测试语音功能的四步方法。

[阅读原文](https://x.com/_philschmid/status/2118039309534072849)

## 内容

Did you know you can use the Gemini API CLI together with your coding agent to test multimodal features like voice and audio? Here is how it works:  
  
1. Use Gemini API CLI to generate speak   
2. Use Chrome with --use-file-for-fake-audio-capture=voice.wav%noloop  
3. Click the mic button via Playwright or browser-use so getUserMedia streams the WAV from 0.0s  
4. Verify the transcript and UI state in the DOM  
  
Prompt below 👇

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2118038937918726144/vid/avc1/3840x2160/kueqtC9ZW6VzGjfS.mp4?tag=29)

[🔗 View on Twitter](https://x.com/_philschmid/status/2118039309534072849/video/1)

💬16🔄6❤️63👀4430📊25
