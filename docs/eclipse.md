[Project Hub](../README.md) · [Installation Guide](installation.md) · [Eclipse](eclipse.md) · [Umbra](umbra.md) · [Development](development.md) · [Acknowledgements](../ACKNOWLEDGEMENTS.md)

# Eclipse · client

## The screen-side app.

Play a Windows or Linux PC’s games on your LG webOS TV, NVIDIA SHIELD TV, Windows PC or Linux desktop. Pair one host for ordinary streaming, or two Umbra hosts for couch co-op.

Eclipse’s additions use AI-assisted coding. [About the development process.](development.md#development-process)

[Choose your download](#downloads) · [Explore the Project Hub](../README.md) · [Eclipse repository](https://github.com/PreceptorOfMagic/Eclipse)

<!-- generated:release:start -->
## Latest release · 24 December 2026

**Eclipse 1.3.8 · Umbra 0.5.4 Windows / 0.5.3 Linux**

Choose what co-op opens on each PC, and set a PC’s volume while you stream from it. Co-op now works when one of the PCs has Intel graphics, instead of showing only the other PC. Umbra for Windows sets up reliably on PCs where it stopped before, and can repair a failed installation.

[Choose your setup](https://preceptorofmagic.github.io/Eclipse-Umbra-Project-Hub/setup.html#choose-setup) · [Co-op with this PC](installation.md#coop-this-pc) · [Eclipse release notes](https://github.com/PreceptorOfMagic/Eclipse/releases/tag/eclipse-v1.3.8) · [Umbra Windows](https://github.com/PreceptorOfMagic/Umbra/releases/tag/umbra-v0.5.4) · [Umbra Linux](https://github.com/PreceptorOfMagic/Umbra/releases/tag/umbra-linux-v0.5.3)
<!-- generated:release:end -->

<a name="downloads"></a>

## Eclipse downloads

Download an attached file under **Assets**, not GitHub’s automatically generated **Source code (zip)** or **Source code (tar.gz)**. Those are developer archives, not installable apps. Use the latest compatible stable release. If no package is attached for your platform, that download is not available.

<a name="webos"></a>

### LG webOS TV

![Eclipse running on an LG webOS TV, showing a paired PC’s apps.](../site/media/eclipse-webos-app.webp)

[LG webOS releases](https://github.com/PreceptorOfMagic/Eclipse/releases)

Open the latest release, expand Assets and choose the package described below. If no release is listed, that package has not been published.

Choose `com.aurora.gamestream_<version>_arm.ipk`. Enable LG Developer Mode, connect webOS Dev Manager and install the IPK; updates keep settings and pairings. Tested on LG G5 / webOS 26. [Full LG TV installation →](installation.md#eclipse-webos)

<a name="shield"></a>

### NVIDIA SHIELD TV

![Eclipse on an NVIDIA SHIELD TV, showing a paired PC’s Desktop, Steam and game entries.](../site/media/eclipse-shield-app.webp)

[NVIDIA SHIELD releases](https://github.com/PreceptorOfMagic/Eclipse/releases)

Open the latest release, expand Assets and choose the package described below. If no release is listed, that package has not been published.

Choose `eclipse-android.apk`. Sideload it on the SHIELD with the Downloader app or `adb install`; updates keep settings and pairings. Tested on a 2019 SHIELD TV (Android 11). It may also run on other Android TV devices, but those are untested. [Full SHIELD installation →](installation.md#eclipse-shield)

<a name="windows"></a>

### Windows x64


![Eclipse running in a normal Windows window](../site/media/eclipse-windows-window.webp)
[Windows x64 releases](https://github.com/PreceptorOfMagic/Eclipse/releases)

Open the latest release, expand Assets and choose the package described below. If no release is listed, that package has not been published.

Choose the installer `eclipse-windows-x64-setup-unsigned.exe` (or the portable `eclipse-windows-x64-unsigned.zip`), verify its checksum and run it; the installer needs no administrator access. Tested on Windows 11; hardware decoding required. [Full Windows installation →](installation.md#eclipse-windows)

<a name="linux"></a>

### Linux x86_64


![Eclipse running in a Linux desktop window](../site/media/eclipse-linux-window.webp)
[Linux x86_64 release](https://github.com/PreceptorOfMagic/Eclipse/releases/latest)

Open the latest release, expand Assets and choose the package described below. If no release is listed, that package has not been published.

Choose the Flatpak `Eclipse-<version>-linux-x86_64.flatpak`, verify its checksum and run `flatpak install --user` on it; it runs on any x86_64 distribution with Flatpak and keeps the tarball’s settings and pairings. Tested on Ubuntu 26.04 with AMD and NVIDIA graphics. The older tarball `eclipse-linux-x86_64.tar.gz` stays on the [1.3.6 release](https://github.com/PreceptorOfMagic/Eclipse/releases/tag/eclipse-v1.3.6); no tarball is published for 1.3.7. [Full Linux installation →](installation.md#eclipse-linux)

<a name="features"></a>

## One client. Both modes.

### Everyday streaming


![Eclipse on Windows streaming one PC’s desktop full screen](../site/media/eclipse-single-host.webp)
Host discovery, PIN pairing, game/desktop launch, configurable resolution, frame rate and bitrate, gamepad/keyboard/mouse input, audio and performance diagnostics. H.264 and HEVC on desktop; additional AV1 and HDR paths depend on platform capabilities. Hold Start on any controller for a shortcut wheel (menu, mouse, keyboard, performance).

### Two-host co-op


![Two Halo players streamed from separate PCs side by side in Eclipse](../site/media/eclipse-two-host.webp)
[Watch both Halo co-op layouts with audio](https://preceptorofmagic.github.io/Eclipse-Umbra-Project-Hub/#showcase).

Side-by-side or stacked independent game sessions, player/controller assignments, audio mixing or selection and a compatible encoder mode negotiated with Umbra. In co-op, the controller’s mouse pointer crosses to the other PC like the Magic Remote’s. [What co-op means, requirements and the system map →](../README.md#how-it-works)

<a name="first-stream"></a>

## After installation

Pair one Umbra host and launch a game or desktop. For two remote PCs, verify each host alone before choosing both in Eclipse. When this PC runs its own co-op half directly, it needs Umbra running but does not need to be paired with itself. [Follow the co-op setup guide.](installation.md#coop-this-pc)

[Pair your first host](installation.md#pairing) · [Compatibility and known gaps](../README.md#status) · [Report a problem](installation.md#diagnostics)

<a name="preview"></a>

## At the client.

[![Eclipse streams one PC, then starts a two-PC co-op session](../site/media/eclipse-coop-switch-poster.webp)](https://preceptorofmagic.github.io/Eclipse-Umbra-Project-Hub/eclipse.html#preview)

**One PC, then two.** Eclipse on Windows, recorded full screen: it streams one PC’s desktop, returns to the library, then opens co-op, picks a layout and starts a two-PC session. Eclipse offers to close the app still running on the first PC before co-op begins. Each half of the finished screen is a different PC, showing its own desktop. [Watch the clip on the website](https://preceptorofmagic.github.io/Eclipse-Umbra-Project-Hub/eclipse.html#preview).

*Recorded by an AI assistant (Claude) while the developer was away, as a capability test: every click and key press was planned in advance and played back automatically on live hosts. Wallpapers: [“Moon Light”](https://steamcommunity.com/sharedfiles/filedetails/?id=1539918440) by Sir Crab and [“KIKI&JIJI”](https://steamcommunity.com/sharedfiles/filedetails/?id=2466412743) (art credited to Ayu) by 鬥丨Dou, from the Wallpaper Engine Steam Workshop.*

[Eclipse/Umbra licence & notices](../LICENSES.md) · [GPL-3.0](../LICENSE.txt)
