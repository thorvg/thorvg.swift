[![LFX Active Contributors](https://insights.linuxfoundation.org/api/badge/active-contributors?project=thorvg&repos=https://github.com/thorvg/thorvg.swift)](https://insights.linuxfoundation.org/project/thorvg/repository/thorvg_thorvg.swift)
[![CodeFactor](https://www.codefactor.io/repository/github/thorvg/thorvg.swift/badge)](https://www.codefactor.io/repository/github/thorvg/thorvg.swift)
[![License](https://img.shields.io/badge/license-MIT-green.svg?style=flat)](LICENSE)
[![Wikipedia](https://img.shields.io/badge/Wikipedia-000000?style=flat&logo=wikipedia&logoColor=white)](https://en.wikipedia.org/wiki/Thor_Vector_Graphics)
[![Discord](https://img.shields.io/badge/Community-5865f2?style=flat&logo=discord&logoColor=white)](https://discord.gg/n25xj6J6HM)
[![OpenCollective](https://img.shields.io/badge/OpenCollective-84B5FC?style=flat&logo=opencollective&logoColor=white)](https://opencollective.com/thorvg)

# ThorVG for Swift

<p align="center">
  <img width="550" height="auto" src="https://github.com/thorvg/thorvg.site/blob/main/readme/logo/animated_brand.svg">
</p>

ThorVG for Swift is a lightweight wrapper around the [ThorVG C++ API](https://github.com/thorvg/thorvg) for rendering Lottie animations in Swift apps. It provides a low-level API for frame-by-frame rendering and ready-to-use SwiftUI and UIKit views with playback controls.

**ThorVG Version:** `v1.1.0` (commit `1b3aed2`)  
**Supported Platforms:** iOS 13.0+, macOS 10.15+

<br />

## Contents
- [Installation](#installation)
- [Usage](#usage)
  - [Low-Level API (Direct Rendering)](#low-level-api-direct-rendering)
  - [High-Level Views API (SwiftUI & UIKit)](#high-level-views-api-swiftui--uikit)
- [Build](#build)
- [Partners](#partners)
- [Communication](#communication)

<br />

## Installation

Add ThorVG for Swift using Swift Package Manager.

### Xcode

Choose **File → Add Package Dependencies**, enter `https://github.com/thorvg/thorvg.swift`, and add the `ThorVGSwift` product to your app target.

### Package.swift

Add the package to your manifest’s `dependencies` array.

```swift
.package(url: "https://github.com/thorvg/thorvg.swift", from: "0.1.0"),
```

Add the library product to the `dependencies` array of each target that uses it.

```swift
.product(name: "ThorVGSwift", package: "thorvg.swift"),
```

Then import the module in your Swift code.

```swift
import ThorVGSwift
```

<br />

## Usage

- [Low-Level API](#low-level-api-direct-rendering) — Render individual Lottie frames into a pixel buffer when you need control over frame selection and output.
- [High-Level Views API](#high-level-views-api-swiftui--uikit) — Display Lottie animations in SwiftUI or UIKit with built-in playback controls.

### Low-Level API (Direct Rendering)

Use `LottieRenderer` to render a Lottie frame into a `UInt32` pixel buffer. Add `animation.json` to your app target’s resources to run this example.

```swift
import CoreGraphics
import Foundation
import ThorVGSwift

do {
    guard let url = Bundle.main.url(forResource: "animation", withExtension: "json") else {
        throw CocoaError(.fileNoSuchFile)
    }

    let lottie = try Lottie(path: url.path)
    let width = 1024
    let height = 1024
    let size = CGSize(width: width, height: height)
    let contentRect = CGRect(origin: .zero, size: size)
    var buffer = [UInt32](repeating: 0, count: width * height)

    try buffer.withUnsafeMutableBufferPointer { pixels in
        let renderer = LottieRenderer(
            lottie,
            size: size,
            buffer: pixels.baseAddress!,
            stride: width,
            pixelFormat: .argb
        )

        try renderer.render(frameIndex: 0, contentRect: contentRect)
    }

    // `buffer` now contains the rendered pixels for the first frame.
} catch {
    print("Could not render the animation: \(error)")
}
```

- `stride` is the number of pixels per row. For a tightly packed buffer, use the image width.
- The supported [pixel formats](swift/Models/PixelFormat.swift) are `.argb` and `.abgr`. Both use premultiplied alpha.
- Pass a different `frameIndex` to render another frame. Use `lottie.numberOfFrames` to determine the animation’s frame count.
- `contentRect` selects the portion of the animation to render. The optional `rotation` argument is measured in degrees and defaults to `0`.

If you already have the animation JSON as a string, create the animation with `try Lottie(string: json)`.

The default engine uses no worker threads. To configure worker threads, create an `Engine(numberOfThreads: 4)` and pass it as the renderer’s `engine:` argument.

### High-Level Views API (SwiftUI & UIKit)

Use `LottieView` in SwiftUI or `LottieUIKitView` in UIKit to display a Lottie animation. Create a `LottieViewModel` and pass it to the view. The view model manages playback state and progress. Call `play()` on the view model to start the animation.

#### SwiftUI

```swift
import SwiftUI
import ThorVGSwift

@available(iOS 14.0, macOS 11.0, *)
struct ContentView: View {
    @State private var viewModel: LottieViewModel?
    @State private var loadError: String?

    var body: some View {
        Group {
            if let viewModel = viewModel {
                LottieView(viewModel: viewModel)
                    .onAppear { viewModel.play() }
                    .onReceive(viewModel.$error) { error in
                        if let error = error {
                            print("Playback error: \(error)")
                        }
                    }
            } else if let loadError = loadError {
                Text(loadError)
            } else {
                ProgressView()
                    .onAppear(perform: loadAnimation)
            }
        }
    }

    private func loadAnimation() {
        guard let url = Bundle.main.url(forResource: "animation", withExtension: "json") else {
            loadError = "animation.json was not found in the app bundle."
            return
        }

        do {
            let lottie = try Lottie(path: url.path)
            let configuration = LottieConfiguration(loopMode: .loop, speed: 1.0)
            viewModel = LottieViewModel(lottie: lottie, configuration: configuration)
        } catch {
            loadError = "Could not load animation.json: \(error.localizedDescription)"
        }
    }
}
```

#### UIKit

```swift
import UIKit
import ThorVGSwift

final class ViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()

        guard let url = Bundle.main.url(forResource: "animation", withExtension: "json") else {
            print("animation.json was not found in the app bundle.")
            return
        }

        do {
            let lottie = try Lottie(path: url.path)
            let configuration = LottieConfiguration(loopMode: .loop, speed: 1.0)
            let viewModel = LottieViewModel(lottie: lottie, configuration: configuration)
            let lottieView = LottieUIKitView(viewModel: viewModel)

            lottieView.onError = { error in
                print("Playback error: \(error)")
            }

            lottieView.translatesAutoresizingMaskIntoConstraints = false
            view.addSubview(lottieView)

            let safeArea = view.safeAreaLayoutGuide
            NSLayoutConstraint.activate([
                lottieView.topAnchor.constraint(equalTo: safeArea.topAnchor),
                lottieView.bottomAnchor.constraint(equalTo: safeArea.bottomAnchor),
                lottieView.leadingAnchor.constraint(equalTo: safeArea.leadingAnchor),
                lottieView.trailingAnchor.constraint(equalTo: safeArea.trailingAnchor)
            ])

            viewModel.play()
        } catch {
            print("Could not load animation.json: \(error)")
        }
    }
}
```

#### Features

- **Animation state** — Manage playback and animation state through `LottieViewModel`.
- **Sizing and scaling** — Set a custom `size` or use the animation’s intrinsic dimensions. Choose aspect fit or aspect fill.
- **Playback controls** — Play, pause, stop, and seek by frame or progress. Adjust playback speed and choose from `playOnce`, `loop`, `repeat`, and `autoReverse`.
- **Playback observation** — Track progress and playback state through published properties. Receive errors through Combine publishers.
- **Rendering** — Reuse the `CGContext` and rendering buffer across frames.

To try the features in an interactive iOS app, open `ThorVGSampleApp/ThorVGSampleApp.xcodeproj` in Xcode and run it. [Sample app guide](ThorVGSampleApp/README.md)

<br />

## Build

### For Package Users
Simply add the package dependency to your `Package.swift` - releases include pre-built XCFramework binaries and require no additional build steps.

```swift
dependencies: [
  .package(url: "https://github.com/thorvg/thorvg.swift", from: "0.1.0")
]
```

### For Local Development & Contributors

Contributors need to build the XCFramework locally, as it's not included in the repository (only in release tags).

#### Prerequisites
- Xcode with command-line tools installed
- Meson and Ninja build tools:
  ```bash
  brew install meson ninja
  ```

#### Building the XCFramework
Before building the Swift package, generate the ThorVG XCFramework:

```bash
# Clone with submodules
git clone --recursive https://github.com/thorvg/thorvg.swift
cd thorvg.swift

# Build the XCFramework (required for local development)
./scripts/build_frameworks.sh
```

The build script will:
1. Automatically detect your Xcode installation and SDK paths
2. Build ThorVG for macOS (arm64 + x86_64), iOS (arm64), and iOS Simulator (arm64)
3. Create `ThorVG.xcframework` containing all platform binaries
4. Generate a standalone macOS library in `lib/` for local development

Build outputs:
- **`ThorVG.xcframework/`** - Multi-platform framework (gitignored, only in releases)
- **`lib/libthorvg-1.a`** - Standalone macOS library (gitignored)

#### Building the Swift Package
Once the XCFramework is built, you can build and test the Swift package:

```bash
swift build    # Build the package
swift test     # Run tests
```

#### Creating a Release

Maintainers can create releases with pre-built binaries:

```bash
# This builds the XCFramework and creates a release commit + tag
./scripts/release.sh 0.1.0
```

See [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md#creating-a-release) for complete release instructions and [docs/RELEASE_POLICY.md](docs/RELEASE_POLICY.md) for the full release policy.

> [!NOTE]
> The build script uses ThorVG's native Meson build system instead of Swift Package Manager compiling C++ directly.
> This approach simplifies maintenance and ensures consistent builds across platforms.

> [!TIP]
> If you're on an Intel Mac and want x86_64 simulator support, you can modify `scripts/build_frameworks.sh` to include both architectures for the simulator. By default, only arm64 is built for simulator (Intel Macs can use it via Rosetta 2).

<br />


## Partners
Corporate partners collaborate with ThorVG through development, integration, and strategic initiatives that help advance the project.
<br />
<br />
<p align="center", href="https://www.canva.com">
  <a href="https://www.canva.com">
  <img width="200" height="auto" src="https://github.com/thorvg/thorvg.site/blob/main/readme/partner_canva.jpg"  alt="Canva">
  </a>
</p>

<br />

If you’re interested in partnering with ThorVG, we’d love to hear from you. Please reach out at thorvg@thorvg.org

<br />

## Communication
For real-time conversations and discussions, join us on [Discord](https://discord.gg/n25xj6J6HM)
