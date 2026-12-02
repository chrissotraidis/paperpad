# PaperPad

<p align="center">
  <img src="apple/app/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png" width="128" height="128" alt="PaperPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 16.3+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-16.3%2B-0A84FF?logo=apple">
  <img alt="PaperBoat engine" src="https://img.shields.io/badge/engine-PaperBoat-5E5CE6">
  <img alt="Native decompiled game code" src="https://img.shields.io/badge/game%20code-native%20decompilation-FF9F0A">
  <img alt="Experimental" src="https://img.shields.io/badge/status-experimental-FFD60A">
  <img alt="ROM not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build PaperPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the PaperPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Paper Mario on iPhone and iPad, built from the decompilation on Harbour Masters’ PaperBoat.**
PaperPad brings native Apple touch controls, a compact settings menu, controller
support, Auto and 1× to 4× rendering, private ROM import and diagnostics to
Paper Mario. Supply your own unmodified Paper Mario (US) 1.0 ROM.

Since 0.2.0, PaperPad runs on [Harbour Masters’ PaperBoat](https://github.com/HarbourMasters/PaperBoat),
with credit to the Paper Mario decompilation and DX, libultraship, Torch and all
included contributors. PaperPad supplies the Apple integration, the native touch
interface and diagnostics. Report app and platform issues here, with the build
and diagnostic log, rather than assuming upstream owns an Apple-port issue.

The earlier ReCut/RT64 build stays available as **PaperPad Original**, a
separate app with separate saves. See the [PaperPad Original reference](docs/ORIGINAL.md).

> [!NOTE]
> **AI disclosure:** PaperPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns PaperPad's workflow, not the authorship of its upstream projects.

## Get PaperPad

Releases publish no app. PaperPad is compiled from the Paper Mario decompilation,
so [PadMint](https://github.com/chrissotraidis/padmint) makes your own copy from
this repository's [latest release](https://github.com/chrissotraidis/paperpad/releases/latest).

You need an Apple Silicon Mac with Xcode and its iOS platform, an iPhone or iPad
on iOS/iPadOS 16.3 or newer, and AltStore Classic, SideStore or Sideloadly.
Once, in Terminal:

```sh
brew install cmake ninja
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose PaperPad. PadMint builds the app and saves an unsigned IPA in your
   Downloads folder.
3. Install the IPA with your sideloading tool. See the
   [unsigned IPA installation guide](docs/INSTALL_IPA.md).
4. Open PaperPad, choose **Choose ROM** and select your own Paper Mario (USA) 1.0
   ROM in Files. PaperPad extracts it privately on the device.

The IPA contains code built from the decompilation. Keep it for yourself.

**Updating:** install the new copy over the old one with the same tool and Apple
ID, and your saves stay.

**No Mac?** You can build the iPhone and iPad app on GitHub's free Mac from
Windows, Linux or any computer with a web browser. Follow
[PadMint's steps](https://github.com/chrissotraidis/padmint#no-mac-build-on-githubs-mac).

## Current status

**PaperPad 0.2.5 is the current release.** It fixes playing on a TV or monitor
connected to an iPad. The game now comes up the right way up and fills the
screen, and it no longer leaves the TV black when going full screen. In November
2026 it was installed over the previous build with saves kept, opened from
PadMint and played on an iPad Pro connected to a 1280×720 TV with a controller.

The PaperBoat app adds a floating analog stick, a three-dot menu with compact
Display & Audio and Touch Settings panels, automatic screen-fit rendering up to
4× with manual choices and a live resolution readout, and safer save writes with
atomic replacement and backup recovery.

Known limits:

- The title-menu animation can stutter. The cause has not been isolated.
- Saves from PaperPad Original are not converted. Earlier progress stays in
  Original, which **Launch Original** in the three-dot menu opens when it is
  installed.
- There is no App Store, TestFlight, signed download or notarized macOS build.

See [PaperBoat development and evidence](docs/PAPERBOAT_DEVELOPMENT.md), the
[0.2.0 release notes](docs/RELEASE_NOTES_0.2.0.md), [current status](docs/STATUS.md),
[technical debt](docs/TECH-DEBT.md) and [known issues](docs/KNOWN-ISSUES.md).

## Frequently asked questions

<details>
<summary><strong>Does PaperPad include Paper Mario?</strong></summary>

No. You must provide your own legally obtained, unmodified Paper Mario (US) 1.0
ROM. Do not open issues requesting game data or download links.

</details>

<details>
<summary><strong>Is there an IPA or App Store build?</strong></summary>

No published IPA. PadMint builds your own on an Apple Silicon Mac or on GitHub's
free Mac (see [Get PaperPad](#get-paperpad)). There is no App Store or
TestFlight build.

</details>

<details>
<summary><strong>Which ROM works?</strong></summary>

Only an unmodified **Paper Mario (US) 1.0** ROM, as `.z64`, `.v64` or `.n64`.
Japan, PAL, iQue and modified or randomized ROMs are not supported, and
PaperPad is not a general Nintendo 64 emulator.

</details>

<details>
<summary><strong>What is PaperPad Original, and will my saves carry over?</strong></summary>

PaperPad Original is the earlier build on the Paper-Mario-ReCut static
recompilation and RT64. It uses a different bundle identifier and save format,
so the two apps can coexist with separate saves, and there is no automatic
conversion. Never install one over the other's identity. Its preview downloads
are retired, and it still builds by hand. See the
[PaperPad Original reference](docs/ORIGINAL.md).

</details>

## Report a problem

Open **Report a Problem** in PaperPad's three-dot menu. Describe the issue, then
choose **Share Diagnostics…** or **Report on GitHub**, which opens a draft for
you to review. Nothing is posted automatically, so attach the diagnostics file
to your issue. Review and redact the report before sharing it.

In a [GitHub issue](https://github.com/chrissotraidis/paperpad/issues), include
the PaperPad version, device and OS, exact reproduction steps, expected and
actual behavior, and a screenshot for visual defects. Report security issues as
described in [Security](SECURITY.md).

Never attach or request ROMs, extracted assets, generated playable code, saves,
signing files, credentials or private device data.

## Build and contribute

The source-development entry point for the PaperBoat app is:

```sh
scripts/build-paperboat.sh device
scripts/check-repo-safety.sh
```

The safety audit rejects game data, generated packages, signing material, likely
credentials, tracked reference checkouts, personal paths and oversized files.

[PaperBoat development](docs/PAPERBOAT_DEVELOPMENT.md) ·
[Build instructions](docs/BUILDING.md) · [Source maintenance](docs/SOURCE_MAINTENANCE.md) ·
[Architecture](docs/ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) ·
[Release checklist](docs/RELEASE_CHECKLIST.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for PaperPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup, building with PadMint and installing, share how it
runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/paperpad/issues)
with your device, its OS version and the steps that led to it.

## License

PaperPad's own code is released under the [GNU GPL v3](LICENSE).
Every dependency retains its own license and rights boundary. The combined tree
should not be described as carrying a single blanket license. The release
includes exact nested sources, notices, build provenance and checksums. See
[RIGHTS_AND_LICENSES.md](RIGHTS_AND_LICENSES.md) and
[docs/DEPENDENCIES.md](docs/DEPENDENCIES.md). Neither document is legal advice.

## Legal

PaperPad is an unofficial, fan-made project. It is not affiliated with, endorsed
by, or sponsored by Nintendo or any upstream project. Paper Mario and all related
game names, characters, copyrights, and trademarks belong to their respective
owners. This repository contains no game data, ROMs, or extracted assets. To use
it, you need your own legally obtained copy of the game, and you build it
yourself on your own machine. Please don't share game files or builds made from
them.
