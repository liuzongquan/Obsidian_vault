---
title: "DirectStorage 1.4 and the Game Asset Conditioning Library 1.2 are now available"
source: "Microsoft for Developers"
category: "技术工程"
score: 65
published: "2026-12-02T01:04:01+08:00"
link: "https://devblogs.microsoft.com/directx/directstorage-1-4-and-the-game-asset-conditioning-library-1-2-are-now-available"
tags: ["DirectStorage", "Zstd", "游戏资产压缩"]
---

# DirectStorage 1.4 and the Game Asset Conditioning Library 1.2 are now available

DirectStorage 1.4与GACL 1.2正式发布，新增CPU/GPU端Zstd解压以缩减游戏体积。

[阅读原文](https://devblogs.microsoft.com/directx/directstorage-1-4-and-the-game-asset-conditioning-library-1-2-are-now-available)

## 内容

Today we're releasing [DirectStorage 1.4](https://www.nuget.org/packages/Microsoft.Direct3D.DirectStorage) and the [Game Asset Conditioning Library (GACL) 1.2](https://github.com/microsoft/Game-Asset-Conditioning-Library). Both previewed earlier this year, in March and June, adding [Zstd](https://github.com/meta/zstd) as a compression option for game assets on Windows. Thank you to everyone who tried the previews and told us what worked and what didn't. With this release, both move out of preview.
Together, DirectStorage 1.4 and GACL 1.2 give developers new options for reducing game size and improving asset streaming on Windows. DirectStorage adds support for Zstd decompression on both the CPU and GPU, while GACL can help textures compress more efficiently before they ship. These releases establish a foundation that we look forward to building on with additional capabilities and performance improvements over time.
[caption id="attachment\_14620" align="aligncenter" width="2400"]![Where GACL and Zstd fit, in one row. Build time, once, in your content pipeline: BCn textures are optionally conditioned with GACL, which is new, then compressed with Zstd, which is new, into the game package that players download and install. Run time, on every load, with DirectStorage 1.4: Zstd is decompressed on the GPU or the CPU, which is new, and conditioned textures are unshuffled, which is new and optional, so textures arrive in GPU memory ready to render.](https://devblogs.microsoft.com/directx/wp-content/uploads/sites/42/2026/11/directstorage-1-4-gacl-zstd-pipeline.webp) Where GACL and Zstd fit: condition and compress once at build time; decompress and unshuffle with DirectStorage on every load.[/caption]

## What's new in DirectStorage 1.4

**Zstd on the CPU or the GPU.** DirectStorage 1.4 adds Zstd to its built-in compression formats, alongside GDeflate. Zstd is an open standard ([RFC 8878](https://www.rfc-editor.org/rfc/rfc8878)), widely used across operating systems, cloud and web, and fast to decompress on the CPU. With Zstd, you choose where decompression runs. DirectStorage uses the GPU where it can, with Microsoft's [open-source Zstd compute shader](https://github.com/microsoft/DirectStorage/tree/main/zstd) on DirectX 12 GPUs, and the CPU otherwise. If you'd rather keep the GPU for rendering, a single setting moves decompression to the CPU.
**Where GPU performance stands.** Zstd decompression on the GPU is faster than it was in the preview, and both Zstd and GDeflate now decompress well beyond what we see real-world games need. GDeflate's simpler format still gives it lower decode latency today, but that simplicity also limits its compression, so Zstd makes game assets smaller, especially with GACL. We'll keep improving Zstd on the GPU, and GDeflate remains fully supported. Use the benchmark sample to measure both on your content.

## Game Asset Conditioning Library 1.2

Textures make up the largest portion of most games' package size. GACL works in your content pipeline to help BCn textures compress better with Zstd: it conditions them, then compresses them with Zstd. It offers three techniques:

* **Shuffle (lossless).** Rearranges BCn data so Zstd finds more matches, for up to a further 10% reduction in compressed size compared with Zstd alone.
* **Block-level entropy reduction, or BLER (lossy, tunable).** Makes BCn blocks that look nearly identical into identical ones. It can reduce compressed size by up to 50% while keeping PSNR at 40 dB or higher, and it supports BC1 to BC5 and BC7. The output is ordinary BCn, so nothing extra happens at load time.
* **Component-level entropy reduction, or CLER (experimental).** Uses machine-learning-based perceptual quality measures to guide entropy reduction. It currently supports BC1.

**Unshuffled as textures load, now including BC7.** DirectStorage 1.4 reverses the shuffle as the data loads, so textures arrive ready to render. It does this for BC1, BC3, BC4 and BC5, and now BC7, because GACL 1.2 moves BC7 split mode out of experimental. GACL 1.2 also adds index prediction coding, remapping and other features that improve compression ratios.
Savings vary widely by texture, so measure on your own content. GACL is open source under the MIT license, on [GitHub](https://github.com/microsoft/Game-Asset-Conditioning-Library) and in [vcpkg](https://github.com/microsoft/vcpkg/tree/master/ports/microsoft-gacl).

## Built with our GPU partners

We've continued to co-engineer with AMD, Intel, NVIDIA and Qualcomm through this release. On some GPUs, DirectStorage 1.4 decompresses Zstd on the CPU instead of the GPU. This applies only to Zstd, and games don't need any changes. For more on this partnership, see our [March announcement](https://devblogs.microsoft.com/directx/directstorage-1-4-release-adds-support-for-zstandard/).

## How you can use it

* **Starting a new project?** Choose Zstd from day one. The same package can be decompressed on the CPU or the GPU, and you can condition textures with GACL as part of your normal build.
* **Building an engine or tools?** Add Zstd and GACL to your content pipeline as an option, so the teams using your engine can adopt them when they're ready.
* **Shipping with GDeflate?** Nothing changes: GDeflate remains fully supported. Try Zstd and GACL on your next project.

## Get started

1. Get [DirectStorage 1.4 from NuGet](https://www.nuget.org/packages/Microsoft.Direct3D.DirectStorage). As with earlier releases, your game ships the DirectStorage runtime (`DStorage.dll` and `DStorageCore.dll`) alongside its executable.
2. Get GACL 1.2 from [GitHub](https://github.com/microsoft/Game-Asset-Conditioning-Library) or [vcpkg](https://github.com/microsoft/vcpkg/tree/master/ports/microsoft-gacl) (the `microsoft-gacl` port) and add it to your content pipeline.
3. Run the [GameAssetConditioningDemo](https://github.com/microsoft/Game-Asset-Conditioning-Library/tree/main/Samples/GameAssetConditioningDemo) sample to see the whole flow: condition and compress textures at build time, then load and render them with DirectStorage and D3D12.
4. Run the [GpuDecompressionBenchmark](https://github.com/microsoft/DirectStorage/tree/main/Samples/GpuDecompressionBenchmark) sample on your own content and target PCs to compare throughput and CPU usage across formats.
5. Read the updated [Developer Guidance](https://github.com/microsoft/DirectStorage/blob/main/Docs/DeveloperGuidance.md) for best practices, such as how to compress Zstd content for the GPU, and the [DirectStorage API documentation](https://learn.microsoft.com/windows/win32/dstorage/dstorage-portal).

## Known issue

**AMD Radeon RX 9000 Series GPUs: use the latest AMD driver.** [AMD Software: Adrenalin Edition 26.11.2](https://www.amd.com/en/resources/support-articles/release-notes/RN-RAD-WIN-26-11-2.html) and newer, available from AMD, fix a crash that some earlier drivers hit when DirectStorage creates a pipeline state object (PSO) for a GACL shader.

## What's next

1.4 is a starting point, and it will keep getting better:

* **Faster Zstd on the GPU.** We'll keep tuning Microsoft's shader in the coming months.
* **More from GACL.** We'll keep developing GACL in the open, including preview features, such as BC7 join mode, that you can try on GitHub today.
* **What you need.** Your feedback sets our priorities, so tell us what you need next.

## Thank you

Thanks to the developers who tried the previews and sent us feedback; to AMD, Intel, NVIDIA and Qualcomm for co-engineering; to the Zstd maintainers and community; and to our colleagues across Xbox, including the Advanced Technology Group, who wrote the GPU Zstd decoder.

## Tell us what you think

Tell us what works, what doesn't and what you need next, especially from real content pipelines and production streaming. Open an issue on the [DirectStorage](https://github.com/microsoft/DirectStorage) or [GACL](https://github.com/microsoft/Game-Asset-Conditioning-Library) GitHub, email [askwindstorage@microsoft.com](mailto:askwindstorage@microsoft.com), or join the [#directstorage](https://discord.gg/directx) channel on the DirectX Discord.
