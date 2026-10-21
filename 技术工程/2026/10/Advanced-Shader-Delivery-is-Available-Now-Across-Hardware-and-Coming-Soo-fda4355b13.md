---
title: "Advanced Shader Delivery is Available Now Across Hardware and Coming Soon to Other Storefronts"
source: "Microsoft for Developers"
category: "技术工程"
score: 70
published: "2026-10-22T00:00:47+08:00"
link: "https://devblogs.microsoft.com/directx/advanced-shader-delivery-is-available-now-across-hardware"
tags: ["ASD", "着色器", "Windows 11"]
---

# Advanced Shader Delivery is Available Now Across Hardware and Coming Soon to Other Storefronts

微软宣布高级着色器交付在AMD、Intel、Nvidia、高通设备全面可用并扩展至Steam等渠道。

[阅读原文](https://devblogs.microsoft.com/directx/advanced-shader-delivery-is-available-now-across-hardware)

## 内容

A few weeks ago, we announced that Advanced Shader Delivery (ASD) is [available for Gears of War: E-Day](https://devblogs.microsoft.com/directx/advanced-shader-delivery-available-for-gears-of-war-e-day-and-coming-soon-across-windows-11/) and teased that the feature is coming to devices across Windows 11. Today, we’re proud to announce that Advanced Shader Delivery is broadly available across the Windows ecosystem on devices powered by AMD, Intel, Nvidia, and Qualcomm!
ASD addresses a PC ecosystem wide challenge by delivering shaders at download of a title- reducing overall loading time, reducing shader stutter in game, and saving on power consumption. Check out the system requirements below for supported hardware and graphics drivers.

### **What’s next?**

We’re also excited to announce that ASD will soon expand beyond the Microsoft Store and XBOX PC app to the Epic Games Store and Steam to deliver a better Windows gaming experience to more players! Epic Games will also roll out ASD support in an upcoming update for Fortnite.
For game developers, we’re continuing to make it easier to enumerate and compile state objects. Our upcoming October Agility SDK release includes important improvements such as partial programs, which will more efficiently compile complex state objects in different configurations.

### **Today: Advanced Shader Delivery Comes to Call of Duty: Modern Warfare 4**

We are also excited to showcase Call of Duty: Modern Warfare 4 as a great example of ASD working across devices. With ASD, shader compilation at first launch takes just a few seconds, compared to several minutes on a typical PC without ASD.
[caption id="attachment\_14286" align="aligncenter" width="1024"][![cod1 image](https://devblogs.microsoft.com/directx/wp-content/uploads/sites/42/2026/10/cod1-1024x576.webp)](https://devblogs.microsoft.com/directx/wp-content/uploads/sites/42/2026/10/cod1.webp) When launching Call of Duty: Modern Warfare 4, a UI string "Precompiled shaders installed" will appear in the bottom left[/caption]
To experience ASD for Call of Duty: Modern Warfare 4, install [the XBOX PC app](https://aka.ms/asdsupport) before downloading.  For the best experience for ASD across [all supported titles](https://developer.microsoft.com/en-us/games/articles/2026/06/expanding-advanced-shader-delivery-support/), make sure your graphics drivers are up to date.

### **Call to Action**

If you’re a game developer looking to solve shader compilation, take a look at [our documentation](https://github.com/microsoft/DirectX-Graphics-Samples/blob/master/Samples/Desktop/D3D12AdvancedShaderDelivery/readme.md) on how to integrate ASD for your title. Here, you’ll find instructions on how to collect state object databases (SODB) and upload them to game storefronts to support pre-compilation for your title today.
For those using Unreal Engine 5.8.4 to develop their title, the ability to integrate SODBs into the process is available today. Here is a link to their [documentation](https://dev.epicgames.com/documentation/unreal-engine/generating-a-state-object-database-for-advanced-shader-delivery) on how to easily build an SODB into the process.
For those using Unity, SODB integration will be available in 2027!

### **System Requirements:**

**OS:** Windows 11 24H2 or higher
**AMD:**
**GPUs supported:** AMD RDNA ™ 1, RDNA 2, RDNA 3, RDNA 3.5, RDNA 4 architectures
**Driver version:** [Adrenalin 26.6.1 or higher](https://www.amd.com/en/resources/support-articles/release-notes/RN-RAD-WIN-26-6-1.html)
**Intel:**
**GPUs supported:** Intel® Arc B-Series: B570, B580, Intel® Core™ Ultra Series 2, Intel® Core™ Ultra Series 3
**Min driver version:** [32.0.101.9150 or higher](https://www.intel.com/content/www/us/en/download/785597/intel-arc-graphics-windows.html)
**Nvidia:**
**GPUs supported:** All RTX GPUs and RTX Spark
**Driver version:** [621.01 or higher](https://www.nvidia.com/en-us/geforce/news/phantom-blade-zero-nvidia-geforce-game-ready-driver/)
**Qualcomm:**
**GPUs supported:** Qualcomm® Snapdragon® X2 Series
**Driver version:** [2026.08.3 or higher](https://softwarecenter.qualcomm.com/catalog/item/Windows_Graphics_Driver?osArch=ARM64&osType=Windows&version=2026.08.3)

### **Feedback?**

For feedback on the Advanced Shader Delivery experience, you can let us know via our [DirectX Discord.](https://discord.com/invite/directx)
