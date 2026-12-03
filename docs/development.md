# Building GridSnap

## What you need

You need the Xcode Command Line Tools with the macOS 26 SDK. GridSnap has no Xcode project. The build script compiles the Swift files directly with `swiftc`.

## Build the app

```sh
git clone https://github.com/konieczkow/gridsnap.git
cd gridsnap
./build.sh            # builds build/GridSnap.app
./build.sh install    # also copies it to /Applications
open /Applications/GridSnap.app
```

## Keep the Accessibility permission between builds

macOS ties the Accessibility permission to the code signature of the app. Without a signing certificate, the build script uses an ad-hoc signature, which changes with every build. You would then have to grant the permission again after each build.

To avoid this, create a self-signed certificate once:

1. Open Keychain Access and choose Certificate Assistant › Create a Certificate.
2. Set the certificate type to "Code Signing" and name the certificate `GridSnap Dev`.

The build script finds this certificate and signs the app with it. To sign with another identity, run `CODESIGN_IDENTITY="name" ./build.sh`.

## Build this fork on a new Mac

1. Install Xcode with the macOS 26 SDK or later, and accept its license once. Use the full path, because plain `xcodebuild` fails when the active developer directory is the Command Line Tools:

   ```sh
   sudo /Applications/Xcode.app/Contents/Developer/usr/bin/xcodebuild -license accept
   ```

2. Create the `GridSnap Dev` certificate (see above) so the Accessibility permission survives rebuilds. Doing this before the first build means you only grant the permission once.
3. Clone and install. `DEVELOPER_DIR` makes the build use Xcode's SDK without changing `xcode-select`:

   ```sh
   git clone git@github.com:theoephraim/gridsnap.git
   cd gridsnap
   DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer ./build.sh install
   open /Applications/GridSnap.app
   ```

4. Turn on GridSnap in System Settings › Privacy & Security › Accessibility.

To pick up changes from the original project, run `git fetch upstream && git merge upstream/master`, then build again.

## Source files

All the code is in `Sources/`:

| File | What it holds |
|---|---|
| `main.swift` | Startup |
| `AX.swift` | The code that finds and moves windows |
| `Grid.swift` | The grid overlay |
| `Themes.swift` | The code that reads a theme and finds its problems |
| `BuiltinThemes.swift` | The ten built-in themes, as JSON |
| `Presets.swift` | Presets |
| `Hotkeys.swift` | Global shortcuts |
| `ShortcutButton.swift` | The button that records a shortcut |
| `SettingsWindow.swift` | The Settings window |
| `Menu.swift` | The menu bar menu |
| `Defaults.swift` | Stored settings |

## App icon

`Resources/icon.png` is the source of the app icon. If you change it, use `iconutil` to regenerate `Resources/AppIcon.icns` from it.
