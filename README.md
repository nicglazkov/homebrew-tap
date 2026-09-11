# Homebrew tap

Casks for my macOS applications. Each one is signed with a Developer ID,
notarized by Apple, and built universal for Apple silicon and Intel.

## Casks

| Cask | What it does | Version |
|---|---|---|
| [**jotbay**](https://nicglazkov.github.io/jotbay/) | Keeps a folder of markdown notes in sync across every machine you own | 1.11.0 |
| [**pixel-audio-bridge**](https://github.com/nicglazkov/pixel-audio-bridge) | Plays your Android phone's audio through whatever your Mac is already playing to | 1.3.0 |
| [**overhang**](https://github.com/nicglazkov/overhang) | Recovers the menu bar icons macOS hides behind the notch | 0.5.3 |
| [**gcloud-dot**](https://nicglazkov.github.io/gcloud-dot/) | Shows in the menu bar whether your gcloud credentials are still alive, and learns how long your sessions last | 1.1.11 |

## Install

```sh
brew install --cask nicglazkov/tap/jotbay
brew install --cask nicglazkov/tap/pixel-audio-bridge
brew install --cask nicglazkov/tap/overhang
brew install --cask nicglazkov/tap/gcloud-dot
```

Or tap once and install by short name afterwards:

```sh
brew tap nicglazkov/tap
brew install --cask pixel-audio-bridge
```

`jotbay`, `pixel-audio-bridge` and `overhang` require macOS 14 or later.
`gcloud-dot` requires macOS 13 or later.

## Extra dependencies

`overhang` needs nothing beyond macOS.

`jotbay` needs `git`, which macOS provides through the Command Line Tools. Its
CLI ships inside the app bundle and is linked as `jotbay`, so the window and the
terminal can never be different versions. Nothing else is required. The app asks
where your notes should live the first time it opens.

`pixel-audio-bridge` needs `scrcpy`, which Homebrew installs for you, and `adb`
from the Android SDK, which it does not. If you have Android Studio, `adb` is
already at `~/Library/Android/sdk/platform-tools`. Otherwise:

```sh
brew install --cask android-platform-tools
```

`adb` is deliberately not a cask dependency. Its upstream archive is replaced in
place rather than versioned, so it periodically fails its checksum, and making it
a hard dependency would take this cask down with it.

`gcloud-dot` needs the Google Cloud CLI, which this cask does not install. It
reads your session by running `gcloud auth print-access-token` and by scanning
gcloud's own logs, so with no `gcloud` on PATH there is nothing for it to report
on. If you do not already have it:

```sh
brew install --cask gcloud-cli
```

It also links a command, `gcloud-dot`, out of the app bundle. Nothing in your
gcloud configuration is modified, by install or by uninstall.

## Updating

```sh
brew update && brew upgrade --cask
```

Every cask declares a `livecheck`, so `brew livecheck` reports new versions
against their GitHub releases.

`jotbay` and `gcloud-dot` can also update themselves. Neither does so behind
Homebrew's back: installed from this tap, `jotbay upgrade` tells you to use your
package manager instead, and `gcloud-dot` runs `brew upgrade` for you. Either
way Homebrew's idea of the installed version stays accurate.

## Uninstalling

```sh
brew uninstall --cask pixel-audio-bridge
```

Add `--zap` to remove preferences and config as well, rather than leaving them
behind for a reinstall.

`brew uninstall --cask --zap jotbay` removes its preferences, background sync and
logs. **It never touches your notes.** Those live in a git repository of your
own, and removing the app is not a reason to delete them.

## Licence

The cask definitions in this repository are MIT licensed. See [LICENSE](LICENSE).
The applications they install are licensed separately, in their own repositories,
and all four are MIT. `gcloud-dot` also embeds a typeface under the SIL Open Font
License, which covers that font file only.
