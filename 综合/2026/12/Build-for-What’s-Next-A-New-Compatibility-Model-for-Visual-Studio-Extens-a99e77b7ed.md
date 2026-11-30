---
title: "Build for What’s Next: A New Compatibility Model for Visual Studio Extensions"
source: "Visual Studio Blog"
category: "综合"
score: 60
published: "2026-12-01T00:00:00+08:00"
link: "https://devblogs.microsoft.com/visualstudio/a-new-compatibility-model-for-visual-studio-extensions/"
tags: ["Visual Studio", "扩展兼容", "多目标SDK"]
---

# Build for What’s Next: A New Compatibility Model for Visual Studio Extensions

Visual Studio 2026 18.12 支持在一个扩展条目下发布多 SDK 目标负载并由 IDE 自动匹配。

[阅读原文](https://devblogs.microsoft.com/visualstudio/a-new-compatibility-model-for-visual-studio-extensions/)

## 内容

Last year, with Visual Studio 2026, we took the first step in modernizing extension compatibility: the Visual Studio Installer now automatically brings your installed VSIX extensions forward when you upgrade from Visual Studio 2022. Extensions built against supported APIs keep working across Visual Studio releases.

Visual Studio 2026 version 18.12 completes the model: extension authors can now build and publish multiple SDK-targeted payloads under one Marketplace entry, and Visual Studio automatically selects the payload that fits each customer’s installation. Adopt the newest APIs without leaving earlier Visual Studio versions behind.

Here’s how the new model works across build tooling, Marketplace publishing, and extension acquisition.

### Build Tooling

Targeting multiple Visual Studio versions is now a project-file change. Declare multiple top-level SDKs and target framework monikers, and the build produces a payload for each one. For example, a project that targets the 17.14 and 18.12 SDKs produces two payloads: the 18.12 payload can use the newest APIs, while the 17.14 payload remains available for compatible Visual Studio installations.

```
<Project Sdk="Microsoft.VisualStudio.Sdk.Build">
  <PropertyGroup>
    <TargetFrameworks>vs17_14;vs18_12</TargetFrameworks>
    <ExtensionType>VisualStudio.Extensibility</ExtensionType>
    <LangVersion>latest</LangVersion>
  </PropertyGroup>
</Project>
```

For detailed instructions and project-file examples, see the updated [extension build tooling](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/ship/create-vsix-with-project-sdk?view=visualstudio) documentation.

### Marketplace

Marketplace now supports multiple payloads under a single extension entry. Authors can upload payloads targeting different SDK versions and manage them together in the updated publishing experience. Customers still see one entry, and the payload details stay behind the scenes, so they can install without choosing among versions.

![Visual Studio Marketplace extension page with the Download menu open, showing Visual Studio 2026 and Visual Studio 2022 (arm64) options](https://devblogs.microsoft.com/visualstudio/wp-content/uploads/sites/4/2026/11/vs18.12_marketplace-extension-download-menu.webp)
![Marketplace publishing page listing extension versions, each with packages for different minimum Visual Studio versions and architectures](https://devblogs.microsoft.com/visualstudio/wp-content/uploads/sites/4/2026/11/vs18.12_marketplace-extension-versions.webp)

Multiple payloads are available for Marketplace entries that support Visual Studio 2022 or later.

### Acquisition

Supporting multiple Visual Studio versions gives authors more choices, but customers should never have to think about it. The installer automatically selects the best available payload for each customer’s version of Visual Studio. For example, if an extension offers payloads built against the 17.14 and 18.12 SDKs, Visual Studio 17.14 receives the 17.14 payload and Visual Studio 18.12 receives the 18.12 payload. Visual Studio applies the same selection logic when the extension is updated.

For more information on how to publish multiple VSIX payloads under one Marketplace entry and how Visual Studio selects which payload to install, please see our [documentation](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/ship/publish-multiple-payloads?view=visualstudio).

### Building what’s next, together

Over the past year, we worked closely with extension authors to understand their compatibility challenges. Together, we shaped a model that is simple, complete, and ready for the complexity of Visual Studio versioning, while honoring the vibrant extension ecosystem we have built over many years.

With Visual Studio 2026 version 18.12, we are releasing the first new 18.x SDK versions in more than a year, and you can publish extensions built against them to Marketplace. New APIs for [common controls](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/advanced/common-controls?view=visualstudio) and support for the new unified [settings](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/recipes/settings?view=visualstudio) experience in Visual Studio are ready for you to use. The developer landscape is changing quickly, especially with AI, and we can’t wait to see how you adapt, modernize, and create entirely new experiences for Visual Studio users. The updated compatibility model is ready. Let’s reignite extension building!

Happy coding!

The post [Build for What’s Next: A New Compatibility Model for Visual Studio Extensions](https://devblogs.microsoft.com/visualstudio/a-new-compatibility-model-for-visual-studio-extensions/) appeared first on [Visual Studio Blog](https://devblogs.microsoft.com/visualstudio).
