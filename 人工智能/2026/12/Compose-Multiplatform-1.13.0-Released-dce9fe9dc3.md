---
title: "Compose Multiplatform 1.13.0 Released"
source: "The JetBrains Blog"
category: "人工智能"
score: 70
published: "2026-12-02T00:35:53+08:00"
link: "https://blog.jetbrains.com/kotlin/2026/12/compose-multiplatform-1-13-0/"
tags: ["Compose", "WebGL互操作", "AppCDS"]
---

# Compose Multiplatform 1.13.0 Released

JetBrains 发布 Compose Multiplatform 1.13.0，新增 SwiftUI/UIKit 自适应尺寸、WebGL 互操作与桌面启动加速。

[阅读原文](https://blog.jetbrains.com/kotlin/2026/12/compose-multiplatform-1-13-0/)

## 内容

Compose Multiplatform 1.13.0 is now available, bringing improvements to the iOS, web, and desktop development experience. Read on for the highlights:

* [Content-based sizing in SwiftUI and UIKit](https://blog.jetbrains.com/kotlin/2026/12/compose-multiplatform-1-13-0/#content-based-sizing-in-swiftui-and-uikit)
* [WebGL interoperability](https://blog.jetbrains.com/kotlin/2026/12/compose-multiplatform-1-13-0/#webgl-interoperability)
* [Faster desktop startup with AppCDS or AOT](https://blog.jetbrains.com/kotlin/2026/12/compose-multiplatform-1-13-0/#faster-desktop-startup-with-appcds-or-aot)

Want the complete picture? Check out [What’s new in Compose Multiplatform 1.13.0](https://kotlinlang.org/docs/multiplatform/whats-new-compose-113.html) or dive into the [release notes on GitHub](https://github.com/JetBrains/compose-multiplatform/releases/tag/v1.13.0).

[Get Started with Compose Multiplatform](https://kotlinlang.org/docs/multiplatform/compose-multiplatform.html)

## Content-based sizing in SwiftUI and UIKit

Compose views embedded in SwiftUI and UIKit layouts can now report their preferred size based on available space, allowing native containers to adapt to the Compose content. You can use it for dynamic content, such as wrapping text or expanding controls, so the native layout can resize the embedded view instead of relying on fixed dimensions.

![Content-based sizing for Compose Multiplatform views in SwiftUI and UIKit](https://blog.jetbrains.com/wp-content/uploads/2026/12/content-based-sizing.png)

See the sizing guides for [SwiftUI](https://kotlinlang.org/docs/multiplatform/compose-swiftui-integration.html#size-compose-views-to-fit-their-content) and [UIKit](https://kotlinlang.org/docs/multiplatform/compose-uikit-integration.html#size-compose-views-to-fit-their-content).

## WebGL interoperability

Want to bring custom graphics, shader effects, or 3D scenes into your web app? The new experimental WebGL API lets you draw into a texture with a WebGL context shared with Compose and display the result right alongside your Compose UI – including content from JavaScript renderers such as three.js.

![WebGL interop](https://blog.jetbrains.com/wp-content/uploads/2026/12/no-dith-2.gif)

Explore [WebGL interoperability](https://kotlinlang.org/docs/multiplatform/compose-webgl-interop.html) to learn more.

## Faster desktop startup with AppCDS or AOT

Desktop apps can now start faster with AppCDS or ahead-of-time (AOT) caching. Depending on the selected mode, you can improve loading time on the first launch or subsequent launches, and optimize the first use of specific features.

For example, [benchmarks on a small demo application](https://kotlinlang.org/docs/multiplatform/whats-new-compose-113.html#faster-desktop-startup-with-appcds-or-aot) showed that the `AotPrebuild` mode made cold starts up to 4.8× faster. Enable it with the `aot {}` block in your `build.gradle.kts` file:

```
import org.jetbrains.compose.desktop.application.dsl.AotMode

compose.desktop {
    application {
        aot {
            mode = AotMode.AotPrebuild
        }
    }
}
```

Learn more about [improving startup time with AppCDS and AOT](https://kotlinlang.org/docs/multiplatform/compose-native-distribution.html#improving-startup-time-with-appcds-and-aot).

---

Compose Multiplatform 1.13.0 also brings updates from [Jetpack Compose 1.13](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release), including the move to the state-based `BasicTextField`, stable `FlexBox`, `Grid`, and `LazyLayoutCacheWindow` APIs.

Ready to give it a try? Update your dependencies, explore the new APIs, and let us know what you think about Compose Multiplatform 1.13.0!

For everything that didn’t make it into this post, head over to [What’s new in Compose Multiplatform 1.13.0](https://kotlinlang.org/docs/multiplatform/whats-new-compose-113.html) or the [full release notes](https://github.com/JetBrains/compose-multiplatform/releases/tag/v1.13.0).
