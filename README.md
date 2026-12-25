# homebrew-iclforge

This is the [Homebrew](https://brew.sh) tap for [ICL Forge](https://github.com/iainchesworthlabs/iclforge), an encoder and decoder for AC-3, E-AC-3, AC-4 and TrueHD. It has two packages. You can install one of them, or the two.

| Package | What it installs | How |
|---|---|---|
| Formula `iclforge` | `forge`, the command-line program | It builds the source of a release. |
| Cask `iclforge` | `forge-gui.app`, the graphical program | It installs the `.dmg` of a release. |

Hearth and Crucible are not in this tap. For them, see the [releases](https://github.com/iainchesworthlabs/iclforge/releases).

## Install

For the command-line program:

```bash
brew install iainchesworthlabs/iclforge/iclforge
```

For the graphical program:

```bash
brew install --cask iainchesworthlabs/iclforge/iclforge
```

The app is for Apple silicon and Intel, and needs macOS 14.4 or later.

Apple did not sign or notarize the app, so macOS blocks it when you open it for the first time. To open it, go to System Settings > Privacy & Security and select **Open Anyway**. As an alternative, run the command that `brew info --cask iclforge` shows.

## The old names

Before `v0.11.0-beta.1`, the formula was `ac3forge` and the cask was `ac3gui`. The programs were `ac3cli` and `ac3gui.app`. `tap_migrations.json` tells Homebrew the new names.

## How the files change

Do not change the formula or the cask here. Change them in [`packaging/homebrew/`](https://github.com/iainchesworthlabs/iclforge/tree/main/packaging/homebrew) of the main repository.

After each release, a workflow there writes the new version and hashes, and opens a pull request here. The Tap Test workflow installs the formula and the cask of the pull request on a macOS runner. Merge the pull request only when this test passes. The test does not check the sound, or that a person can open the app when macOS blocks it. For the steps, see [Releasing](https://github.com/iainchesworthlabs/iclforge/blob/main/docs/releasing.md#homebrew-formula-and-cask).
