---
title: "Kotlin 2.5.0 Released"
source: "The JetBrains Blog"
category: "人工智能"
score: 72
published: "2026-12-02T20:15:24+08:00"
link: "https://blog.jetbrains.com/kotlin/2026/12/kotlin-2-5-0-released/"
tags: ["Kotlin 2.5.0", "Kotlin/Wasm", "Swift export"]
---

# Kotlin 2.5.0 Released

JetBrains发布Kotlin 2.5.0，Kotlin/Wasm转为Stable，并带来语言、标准库与多平台发布格式更新。

[阅读原文](https://blog.jetbrains.com/kotlin/2026/12/kotlin-2-5-0-released/)

## 内容

The Kotlin 2.5.0 release is out and Kotlin/Wasm is Stable! Here are the main highlights:

* **Language:** Stable name-based destructuring in `only-syntax` mode, unused return value checker, and improved compile-time constants.
* **Standard library**: New experimental functions for simplifying common patterns with `if` expressions and experimental support for Unicode code points.
* **Kotlin/JVM:** Support for Java 28.
* **Kotlin/Native**: Swift export in Beta with a new DSL.
* **Kotlin Multiplatform**: New publication format for multiplatform libraries.
* **Kotlin/JS**: Support for the `es202`0 target.
* **Kotlin compiler**: More consistent inline function behavior during `klib` compilation.

For the complete list of changes, see [What’s new in Kotlin 2.5.0](https://kotlinlang.org/docs/whatsnew25.html) or the [release notes on GitHub](https://github.com/JetBrains/kotlin/releases/tag/v2.5.0).

We’ve launched the [Kotlin Security Newsletter](https://kotlinlang.org/security-newsletter/), a monthly digest of security fixes across Kotlin and its ecosystem.

## How to install Kotlin 2.5.0

The latest version of Kotlin is included in the latest versions of [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) and [Android Studio](https://developer.android.com/studio).

To update to the new Kotlin version, make sure your IDE is updated to the latest version and [change the Kotlin version](https://kotlinlang.org/docs/releases.html#update-to-a-new-kotlin-version) to 2.5.0 in your build scripts.

If you need the command-line compiler, download it from the [GitHub release page](https://github.com/JetBrains/kotlin/releases/tag/v2.5.0).

**If you run into any problems:**

* Find help on [Slack](https://app.slack.com/client/T09229ZC6) ([get an invite](https://surveys.jetbrains.com/s3/kotlin-slack-sign-up)).
* Report issues to our issue tracker, [YouTrack](https://youtrack.jetbrains.com/issues/KT).

Stay up to date with the latest Kotlin features! Subscribe to receive Kotlin updates by filling out the form at the bottom of this post. ⬇️

## Top issue reporters from YouTrack

[Andreas Malik](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20gamalik) (21 issues), [liutikas](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20liutikas) (12 issues), [Oliver O.](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20Oliver_O) (12 issues), [Louis CAD](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20louis.cad) (11 issues), [MukjepScarlet](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20MukjepScarlet) (11 issues), [Ian Brandt](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20ianbrandt) (10 issues), [Julia McClellan](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20juliamcclellan) (9 issues), [Yu Bao from PayPal Cyber Security Team](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20August829) (8 issues), [Francesco Protopapa](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20francesco.protopapa22) (8 issues), [Robert Jaros](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20rjaros) (8 issues), [Pau M](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20apolo) (7 issues), [József Bartók](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20jbartok) (7 issues), [Troels Lund](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20troels.1) (7 issues), [Zac Sweers](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20ZacSweers) (7 issues), [Carter Jernigan](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20carter.jernigan) (6 issues), [Dmitry Stakhov](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20nagatsuka.akiya) (6 issues), [Niklas Baudy](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20vanniktech) (6 issues), [Sterling Albury](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20fluxxion82) (5 issues), [freya02](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20freya022) (5 issues), and [Mikhail Porotkin](https://youtrack.jetbrains.com/issues/?q=project:%20KT,%20KTIJ%20created:%202026-05-03%20..%202026-11-02%20reporter:%20mikhail.porotkin) (5 issues).

## External contributors

We’d like to thank all of our contributors whose pull requests were included in this release:

[AFH7233](https://github.com/AFH7233), [anastabe](https://github.com/anastabe), [autonomousapps](https://github.com/autonomousapps), [bacecek](https://github.com/bacecek), [christianaurichzm](https://github.com/christianaurichzm), [DevSrSouza](https://github.com/DevSrSouza), [dewantawsif](https://github.com/dewantawsif), [findyourexit](https://github.com/findyourexit), [gavr123456789](https://github.com/gavr123456789), [GeorgeChernyshov](https://github.com/GeorgeChernyshov), [gmjneko](https://github.com/gmjneko), [GtechGovind](https://github.com/GtechGovind), [gw111zz](https://github.com/gw111zz), [HamidRezaLS](https://github.com/HamidRezaLS), [ItsEmpa](https://github.com/ItsEmpa), [kcolford](https://github.com/kcolford), [linhandev](https://github.com/linhandev), [lnteng](https://github.com/lnteng), [loadkrnis](https://github.com/loadkrnis), [marcowuethrich](https://github.com/marcowuethrich), [maureenCindy](https://github.com/maureenCindy), [Maxerns](https://github.com/Maxerns), [minavtafreshi](https://github.com/minavtafreshi), [mole828](https://github.com/mole828), [monomere](https://github.com/monomere), [MukjepScarlet](https://github.com/MukjepScarlet), [murfel](https://github.com/murfel), [napanch](https://github.com/napanch), [phantom2291](https://github.com/phantom2291), [Pitel](https://github.com/Pitel), [reuben](https://github.com/reuben), [scaventz](https://github.com/scaventz), [sjrd](https://github.com/sjrd), [stsspu](https://github.com/stsspu), [sunnyboy33](https://github.com/sunnyboy33), [tejasM17](https://github.com/tejasM17), [ternbusty](https://github.com/ternbusty), [tessoir](https://github.com/tessoir), [ugliansky](https://github.com/ugliansky), [uny](https://github.com/uny), [vibingkevin](https://github.com/vibingkevin), [vladd-g](https://github.com/vladd-g), [wordyarc](https://github.com/wordyarc), [xxfast](https://github.com/xxfast), [ZacSweers](https://github.com/ZacSweers), and [zoobestik](https://github.com/zoobestik).

## Special thanks to our EAP Champions

* [Alexander Nozik](https://x.com/noraltavir)
* [Anderson Lameck](https://x.com/andy_lamax)
* [Asapha](https://kotlinlang.slack.com/team/U7K0W1Q67)
* [Benoit Lubek](https://github.com/BoD)
* [Bernd Prünster](https://github.com/JesusMcCloud)
* [David Lopez](https://github.com/HagamosVideojuegos)
* [Dayan Ruben](https://github.com/dayanruben)
* [Florian Schreiber](https://github.com/molikuner)
* [Ivan Canet](https://ivan.canet.dev/)
* [Jake Wharton](https://jakewharton.com/)
* [Johannes Svensson](https://www.linkedin.com/in/johannessvensson/)
* [Josh Stagg](https://kotlinlang.slack.com/team/U03PLFM837A)
* [Łukasz Wasylkowski](https://www.linkedin.com/in/lukasz-wasylkowski/)
* [Mohamed Rejeb](https://github.com/MohamedRejeb)
* [Olaf Gottschalk](https://github.com/Zordid)
* [Rick Clephas](https://github.com/rickclephas)
* [Robert Jaros](https://github.com/rjaros)
* [Sechaba Mofokeng](https://github.com/msotho)
* [Sergey Chernov](https://github.com/seregamorph)
* [Sterling Albury](https://sterlingalbury.com/)
* [Yang](https://github.com/ychescale9)
* [Yuri Geronimus](https://www.linkedin.com/in/yuri-geronimus/)
* [Zac Sweers](https://bsky.app/profile/zacsweers.dev)

# Further reading

* [What’s new in Kotlin 2.5.0 documentation](https://kotlinlang.org/docs/whatsnew25.html)
* [Kotlin 2.5.0 compatibility guide](https://kotlinlang.org/docs/compatibility-guide-25.html)
* [Kotlin EAP Champions](https://blog.jetbrains.com/kotlin/2022/11/eap-champions/)
