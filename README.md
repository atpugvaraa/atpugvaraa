<h1 align="center">Aarav Gupta</h1>
<p align="center">
  Software Engineer · Apple platforms, systems &amp; mobile security
  <br/>
  <a href="https://www.linkedin.com/in/atpugvaraa">LinkedIn</a> ·
  <a href="https://x.com/atpugvaraa">X</a> ·
  <a href="mailto:atpugvaraa@gmail.com">Email</a> ·
  <a href="https://cisum.studio">cisum.studio</a>
</p>

```swift
struct AaravGupta: Him, iOSDeveloper, SecurityResearcher {
    let daily    = ["Swift", "SwiftUI", "UIKit", "AppKit", "Objective-C"]
    let shipped  = ["C", "Go", "Rust", "TypeScript / React Native", "Kotlin"]
    let alsoIn   = ["Java"]
    let lowLevel = ["AArch64 / ARM assembly", "Mach-O", "WebKit / JavaScriptCore"]
    let learning = ["C++", "XNU internals"]

    let now  = "App Dev Head @ GDG TIET, building Spool with 30 students"
    let goal = "build great things for Apple platforms, and understand how they break"
}
```

### 🚢 Shipped

| | |
|---|---|
| **[cisum](https://github.com/cisumapp/cisum)** | Music client for iOS, macOS and Android, built on my own Swift SDKs. 300+ users; skip latency down from 1.2s+ to under 340 ms cold (~156 ms cached), with launch warm-up and next-track pre-resolving. Rebuilt from the ground up as v2.0 in June 2026. [TestFlight](https://testflight.apple.com/join/xDWsYvE1) |
| **[swan](https://github.com/atpugvaraa/swan)** | Swift for Android and the JVM, from one CLI. `swift android run` builds, installs and launches an app with no Gradle project and no hand-written Java or Kotlin, `swift jvm run` puts Swift inside a desktop Java program, and a Swift class can extend a Java class. On Homebrew. |
| **[swift.js](https://github.com/atpugvaraa/swift.js)** | Write SwiftUI, ship to the web: a SwiftUI → Next.js transpiler. It emits TSX checked by `tsc`, and reports anything it can't translate by file and line. New projects come from [create-swiftjs-app](https://github.com/atpugvaraa/create-swiftjs-app), a CLI written in Go. On Homebrew. |
| **[Saturnalia](https://apps.apple.com/in/app/saturnalia-26/id6781696325)** | Official app for Thapar's techno-cultural fest. Published both the 2025 and 2026 editions from my developer account: 1,800+ iOS downloads in 2025, and 2,600+ in 2026. For 2026 I wrote most of the Swift/KMP prototype, then Sign in with Apple and iOS fixes in the team's Expo app. |
| **[Zyber](https://apps.apple.com/in/app/zyber-social-networking/id6762185716)** | Social app with 6,100+ registered users. I've handled its App Store builds and releases from 2.0.1 to 3.0.5, first as an intern and still today, plus iOS fixes like the move to UIScene that stopped it crashing on iOS 27. |
| **Helix 26'** | Thapar's annual tech fest app (since replaced by Saturnalia 26 on the App Store). I added the chatbot, fixed the broken React Native iOS build and published it to the App Store. |
| **[paperwait](https://github.com/atpugvaraa/paperwait)** | Objective-C: turns an iPad into a drawing tablet / trackpad for a Mac over MultipeerConnectivity. |

### 🔧 Building

| | |
|---|---|
| **[Spool](https://github.com/atpugvaraa/Spool)** | Open-source, AI-native design editor in Rust/GPUI, where a project is plain HTML, CSS and SVG. Ask for a change and an AI agent makes it on its own branch, ready to compare and merge. I lead the 30-student team building it at GDG TIET. |
| **[hosmas](https://github.com/atpugvaraa/hosmas)** | One native SwiftUI client for my hostel and canteen apps (FretBox, HungerBox), with caching, on a pure-Swift package that also compiles for Android. |
| **[We-Ate](https://github.com/atpugvaraa/We-Ate)** | My MacBook as a V8: the Force Touch trackpad is the throttle, the real cooling fan revs through AppleSMC, and the engine sound is synthesized live from crank angle. |
| **[desarray](https://github.com/atpugvaraa/desarray)** | Native macOS menu-bar x-ray: drag a frame over any app or website to see its element boxes, spacing and sizes, live. |
| **HealthPod** | Internship (iOS lead): built the iOS app from scratch, owned the architecture, and ran it through a 20-tester TestFlight beta. Pre-launch. |

### 🔬 Security research

I reproduce and take apart public iOS research to learn it properly. All credit goes to the original authors.

- **[heavykatana](https://github.com/atpugvaraa/heavykatana)**: notes on the DarkSword WebKit JS chain by [@zeroxjf](https://github.com/zeroxjf)
- **[shinobu](https://github.com/atpugvaraa/shinobu)**: running the iOS 26.1 PoC by [@GenericCoding](https://github.com/GenericCoding) & [@zeroxjf](https://github.com/zeroxjf) on my own iPhone 14
- **[pois0nSword](https://github.com/GenericCoding/pois0nSword)** by @GenericCoding: I contributed the JSON offset loader and iPhone 14 / iOS 26.1 offsets ([PR #8](https://github.com/GenericCoding/pois0nSword/pull/8))
- **[YouTubeSDK](https://github.com/atpugvaraa/YouTubeSDK)**: Swift SDK for YouTube's InnerTube API (interoperability research)

### 🤝 Open source

- **[Ora Browser](https://github.com/the-ora/browser/pulls?q=is%3Apr+author%3Aatpugvaraa+is%3Amerged)** (2.2k★ macOS browser): 7 merged PRs, including a macOS 14 `WindowDragGesture` backport, sandboxed extension imports, a favicon-loading crash fix, and sidebar / traffic-light work.

<details>
<summary>More side projects</summary>

[ARMd](https://github.com/atpugvaraa/ARMd) (Keil ARM7 assembly → native AArch64 on Apple Silicon, via Homebrew) ·
[portless](https://github.com/atpugvaraa/portless) (plain C: gives every local dev server a name) ·
[strings](https://github.com/atpugvaraa/strings1) (guitar tuner in Swift, just started) ·
[skills](https://github.com/atpugvaraa/skills) (my agent skills for Claude Code and Codex) ·
[forbidden-pasta](https://github.com/atpugvaraa/forbidden-pasta) (blocks pasting into AI chats, so I write the code myself) ·
[addictshun](https://github.com/atpugvaraa/addictshun) (anti-doomscrolling) ·
[DheetCode](https://github.com/atpugvaraa/DheetCode) (screen lock until you solve a LeetCode) ·
[QuickUI](https://github.com/atpugvaraa/QuickUI) (SwiftUI-style API on Raylib) ·
[quickly](https://github.com/atpugvaraa/quickly) (Swift package manager, being rebuilt) ·
[AppRouter](https://github.com/atpugvaraa/AppRouter) ·
[Aesthetics](https://github.com/atpugvaraa/Aesthetics) ·
[NodeJS.swift](https://github.com/atpugvaraa/NodeJS.swift) ·
[Bookmarkd](https://github.com/atpugvaraa/Bookmarkd) ·
[Venn](https://github.com/atpugvaraa/Venn) ·
[Project: Arise](https://github.com/atpugvaraa/Project-Arise) (Go + raylib, written by hand with no AI) ·
[ringo](https://github.com/atpugvaraa/ringo)

</details>

<sub>Hindi · English · German (elementary) · French, Russian, Japanese (wannabe)</sub>
