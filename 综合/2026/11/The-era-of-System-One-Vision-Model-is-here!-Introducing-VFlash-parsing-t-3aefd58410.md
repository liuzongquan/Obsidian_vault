---
title: "The era of System One Vision Model is here! Introducing VFlash: parsing the visual world in parallel..."
source: "Jim Fan(@DrJimFan)"
category: "综合"
score: 87
published: "2026-11-06T00:31:58+08:00"
link: "https://x.com/DrJimFan/status/2118380813498892301"
tags: ["VFlash", "System-1 VLM", "边缘推理"]
---

# The era of System One Vision Model is here! Introducing VFlash: parsing the visual world in parallel...

Jim Fan发布开源VFlash视觉模型，动作解码快12倍，3D轨迹误差降61%。

[阅读原文](https://x.com/DrJimFan/status/2118380813498892301)

## 内容

The era of System One Vision Model is here! Introducing VFlash: parsing the visual world in parallel at unmatched speeds for Physical AI.  
  
Most embodied prediction tasks like object localization, robot trajectory planning, and dense 3D motion are fixed-length float vectors. For example, a bounding box is always 6 tokens, a 10-waypoint robot arm trajectory is 54: we know these beforehand. Instead of decoding one token at a time, we can output the entire geometric shape in one go.   
  
VFlash enables up to 12x faster action decoding and a 5.1x overall robot inference speedup on edge GPUs like the Jetson Thor and DGX Spark. What’s surprising is that it ends up even more accurate than the VLM backbone, with up to 61% lower 3D trajectory error. The intuition is that VFlash avoids the cascading errors of autoregressive decoding, where every coordinate is written in ink and every later point loses the chance to backspace.  
  
Everything that moves will be autonomous, and everything autonomous will need to think on its own chip. The next inference revolution is physical reasoning at the speed of reflex.  
  
And as always, it’s open paper, open source! Link in thread:

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2118374869645864960/vid/avc1/3840x2160/4KKdRrgyqBnLezX6.mp4?tag=29)

[🔗 View on Twitter](https://x.com/DrJimFan/status/2118380813498892301/video/1)

💬91🔄86❤️843👀38881📊257
