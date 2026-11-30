# SwiftCraft Launcher Homebrew Tap

The official Homebrew Tap for [Swift Craft Launcher](https://github.com/suhang12332/Swift-Craft-Launcher), a modern Minecraft launcher for macOS built with SwiftUI.

## Features

- One-command installation via Homebrew Cask
- Native builds for Apple Silicon and Intel Macs
- Automatic updates with `brew upgrade`
- Complete cleanup of app data with `--zap`
- Version tracking via GitHub releases

## Installation

```bash
brew install --cask suhang12332/swiftcraftlauncher/swift-craft-launcher
```

Or add the tap first:

```bash
brew tap suhang12332/swiftcraftlauncher
brew install --cask swift-craft-launcher
```

## Management

Update:

```bash
brew update
brew upgrade --cask swift-craft-launcher
```

Uninstall:

```bash
brew uninstall --cask swift-craft-launcher
```

Uninstall and remove all user data:

```bash
brew uninstall --zap --cask swift-craft-launcher
```

Remove the tap:

```bash
brew untap suhang12332/swiftcraftlauncher
```

## Cleanup Paths

When using `--zap`, the following locations are removed:

- `~/Library/Application Support/Swift Craft Launcher`
- `~/Library/Caches/com.su.code.SwiftCraftLauncher`
- `~/Library/Logs/Swift Craft Launcher`
- `~/Library/Preferences/com.su.code.SwiftCraftLauncher.plist`
- `~/Library/Saved Application State/com.su.code.SwiftCraftLauncher.savedState`

## Requirements

- macOS 14.0 (Sonoma) or later
- Apple Silicon or Intel processor

## License

AGPL-3.0. This tap follows the same license as the main project.
