[Project Hub](../README.md) · [Installation Guide](installation.md) · [Eclipse](eclipse.md) · [Umbra](umbra.md) · [Development](development.md) · [Acknowledgements](../ACKNOWLEDGEMENTS.md)

# Streaming features

<a name="features"></a>

## Familiar streaming. More ways to play together.

The everyday capabilities come from Moonlight, Sunshine, Moonlight TV, Aurora and Apollo. Eclipse/Umbra builds on that work with coordinated two-host play, device routing and practical improvements. Expand a group for the details.

### The streaming foundation we keep

#### Your PC, remotely

Discover or add a host, pair with a PIN, browse its apps and launch a game or desktop. Video and audio come to Eclipse; your input goes back to the PC. Apollo supplies Umbra’s browser-based host configuration, app management, on-demand virtual displays and per-client permissions.

#### Control picture and sound

Choose resolution, frame rate, bitrate, codec and audio options to suit your connection. H.264 and HEVC are available on current desktop paths; compatible webOS paths can expose AV1 and HDR, and the NVIDIA SHIELD offers HDR10 where the TV supports it. Availability is hardware-dependent, not a promise that every combination is tested. Ordinary streaming retains compatible stereo/surround options and stream statistics.

#### Use the controls you have

Gamepads, keyboard, mouse, an on-screen keyboard and a gamepad-controlled virtual mouse remain part of the client experience. Rumble, gyro, touchpad and other controller features depend on the device and platform. Apollo’s host permissions, text-clipboard support and automation hooks are retained; individual client support still matters.

### What Eclipse/Umbra adds and improves

The [hardware matrix](../README.md#status) records the testing limits; the [installation guide](installation.md) covers the packages for each platform.

<a name="features-coop"></a>

<details>

<summary>Two independent PCs, one shared view — Both layouts, automatic desktops and compatible encoding</summary>

#### Side-by-side or stacked co-op

Choose two Umbra PCs and a layout. On a TV or separate client, each PC sends its pane and Eclipse combines compatible HEVC picture data before decoding the shared view. With Eclipse running on one of the two PCs in the new local mode, that PC’s half is shown directly instead. Neither game needs split-screen support, but joining the same world still depends on the games and accounts.

#### Desktops that fit their panes

Eclipse requests Umbra’s built-in Co-op Pane at the required size. Windows sees a pane-sized virtual desktop, rather than having half of a full desktop cut off. The pane is managed by the co-op session and normally hidden from ordinary app editing. You should not need to create an application or change hidden host settings.

#### Choose what co-op opens

Since Eclipse 1.3.8, the co-op screen has an App row. Open the same app on both PCs, or a different one on each, such as Steam Big Picture or a game. The apps are the ones each PC already offers for ordinary streaming. “Co-op desktop” opens the plain desktop, as before.

#### Pair-aware encoder selection

Known NVIDIA pairs use the native HEVC route. For every other pair of NVIDIA, AMD and Intel graphics, both hosts use the custom GPU HEVC path so their encoded structures match. Intel needs Eclipse 1.3.8 and Umbra 0.5.4 for Windows; it was tested with an Intel HD 615 and an NVIDIA card. It works, but that small 2016 chip encodes only about 10 pictures per second for half of a 1080p screen, which is too slow to play; newer Intel graphics have not been measured. Two physical AMD hosts, and AMD with Intel, have not been tested on the project rig. Required encoder components must be included on both hosts. Umbra 0.5.4 for Windows reports its graphics card make; for other hosts the first co-op launch asks once.

[How compressed-frame composition works](development.md#composition)

</details>

<a name="features-session"></a>

<details>

<summary>One co-op session to manage — A shared bandwidth budget, pause, resume and quit</summary>

#### One total video bitrate

By default, Eclipse divides the selected video bitrate between the two hosts instead of requesting the full amount from each. Your normal quality setting therefore describes the combined video budget. Actual network traffic also includes audio, protocol overhead and recovery traffic.

#### Disconnect to pause; Quit to finish

Disconnect preserves a resumable two-host session. Returning to co-op reconnects to those desktops; changing orientation on resume rebuilds the pane displays. Quit game is the separate action that ends both host applications. Resume has been exercised from the Windows and Linux clients; the end-both-hosts check has been recorded from the Linux and Windows clients, with broader packaged-platform checks still needed.

[![Disconnect, resume, then Quit game ends both PCs (plays on the website)](../site/media/eclipse-coop-pause-poster.webp)](https://preceptorofmagic.github.io/Eclipse-Umbra-Project-Hub/index.html#features-session)

Disconnect from the stream overlay leaves both PCs’ sessions running: the Co-op Pane tile stays live, and choosing Resume streaming on it reconnects both. Quit game then ends both.

*Recorded by an AI assistant (Claude) while the developer was away, as a capability test: every click and key press was planned in advance and played back automatically on live hosts. Wallpapers: [“Moon Light”](https://steamcommunity.com/sharedfiles/filedetails/?id=1539918440) by Sir Crab and [“KIKI&JIJI”](https://steamcommunity.com/sharedfiles/filedetails/?id=2466412743) (art credited to Ayu) by 鬥丨Dou, from the Wallpaper Engine Steam Workshop.*

#### More useful launch failures

A busy host is identified so you can resolve its existing session. Missing launch permission points you to the host’s Clients settings. In 1.3.7, the first PC’s stream stays visible while Eclipse waits for the second PC; after 20 seconds it asks whether to keep waiting, up to one minute, or end.

</details>

<a name="features-input"></a>

<details>

<summary>Controls go to the right PC — Remembered controllers, pane-aware pointing and Nintendo layouts</summary>

#### Named, remembered controller assignments

The co-op launch screen and Settings → Co-op let you assign controllers to each PC. Assignments are remembered, and disconnected controllers remain manageable. Eclipse 1.3.7 supports up to 16 controllers per stream (five were exercised together on Windows); the game may support fewer players. Steam Controller (2026) support is included on Windows and Linux, with Linux hardware testing still outstanding.

![Co-op session dialog listing an Xbox 360 Controller under VEGA and a PS4 Controller under the second PC](../site/media/eclipse-coop-controllers.webp)

Shown with two virtual controllers emulated on the client PC.

#### Mouse and keyboard routing

Pane-aware pointer routing translates coordinates into the target desktop. A drag stays with the PC where the button was pressed, and a key release returns to the PC that received its press. You can instead choose “Assign mouse and keyboard like controllers” to pin devices to a PC for the session. Since Eclipse 1.3.5 the controller’s virtual mouse keeps its own position and crosses to the other PC the same way, except when Eclipse runs on one of the two PCs; in the older two-stream mode, other relative mouse input still goes to the first PC. Windows routing has recorded tests; TV coverage is less complete. In 1.3.7’s local co-op mode on Windows and GNOME/KDE Wayland, the ordinary mouse crosses between this PC’s half and the streamed half at the divider.

[![The pointer crossing from one PC’s half to the other’s (plays on the website)](../site/media/eclipse-coop-pointer-poster.webp)](https://preceptorofmagic.github.io/Eclipse-Umbra-Project-Hub/index.html#features-input)

One mouse, two PCs: crossing the middle line moves input to the other PC. The moving cursor and a right-click menu in each half show which desktop receives input.

*19 seconds · Silent. Recorded by an AI assistant (Codex) as a capability test: every click and key press was planned in advance and played back automatically on live hosts. Real host cursors were enlarged for visibility. Wallpapers: [“Moon Light”](https://steamcommunity.com/sharedfiles/filedetails/?id=1539918440) by Sir Crab and [“KIKI&JIJI”](https://steamcommunity.com/sharedfiles/filedetails/?id=2466412743) (art credited to Ayu) by 鬥丨Dou, from the Wallpaper Engine Steam Workshop.*

#### Nintendo buttons, without remapping every pad

Detected Switch Pro/Joy-Con controllers can follow their printed A/B/X/Y labels or Xbox-style physical positions. Other controllers keep their normal mapping. On the NVIDIA SHIELD, each controller’s buttons are matched from the buttons Android reports for it, so a mapping written for another Android version cannot misplace them. Recognition is device-dependent, so untested third-party pads may need a report.

#### Remotes do not take the first gamepad slot

Recognised TV/media remotes are excluded from webOS game-controller allocation, and on the NVIDIA SHIELD a remote is never a player’s controller. On desktop platforms, remote-like devices are placed in higher slots so ordinary gamepads get the low player slots.

[Input ownership and local-host limitations](development.md#input-routing)

</details>

<a name="features-audio"></a>

<details>

<summary>Two games, with sound you control — Stereo mixing, speaker restoration and shared sounds played once</summary>

#### Mix both PCs or listen to one

Co-op receives stereo audio from each host. Play the shared mix through the client’s output, or select one player’s sound. An advanced buffer setting trades tolerance of uneven arrival for added delay. Co-op’s stereo mixer is separate from the inherited surround options for ordinary streaming.

#### Return the host to its real speakers

Umbra remembers the playback endpoint before switching to streaming audio and restores it after the session. Recovery also handles a display’s audio device returning late or being recreated by Windows under a different identity, reducing the chance of a PC being left on silent virtual speakers.

#### Set a PC’s volume while you stream

Set how loud a PC is while you stream from it, and single programs on it, such as a chat program at 30%. Open it in Settings → Host Settings, or hold OK (or the mouse button) on a computer in the list. Umbra puts the PC’s own levels back when the stream ends. This needs Eclipse 1.3.8 and Umbra 0.5.4 for Windows.

**Tradeoffs.** A program closed before the stream ends keeps its streaming volume on that audio device until you change it in Windows’ volume mixer. Volume with sound playing on the PC’s own speakers has not been tested.

#### Play shared sounds once

When both games play the same narration, music or effect, Eclipse’s passive gate compares the two PCs’ sound in six frequency bands and mutes the later copy where they match. This reduces matching duplicate sounds; effectiveness varies with the material. **Settings → Co-op → Play shared sounds once** offers Accurate (the default), Fast and Off. Since Eclipse 1.3.4 the gate keeps sounds only one PC played: a band reopens as soon as the later PC plays something the other PC did not, a much quieter copy cannot remove a louder sound, and a sound is no longer removed because of a copy that was itself removed.

**Audio delay.** Accurate holds both streams for its look-ahead plus 5 ms (45 ms by default; a slider sets the look-ahead from 0 to 100 ms), so it can hear each copy start before removing it. Fast holds them for 5 ms (240 samples at 48 kHz) and predicts when a copy is coming. Player 2 already fills a 40 ms buffer to smooth network timing. The gate adds no intentional video buffering. Where Eclipse feeds the speakers itself (Windows, and Linux with PulseAudio), Accurate currently runs as Fast. Off, or listening to one PC, bypasses the gate’s extra delay.

**Tradeoffs.** While a band is closed on a copy, other sound the later PC plays in that band can be muted with it. After enough shared sound, the gate balances the PCs’ volumes by up to 6 dB each. Some games pick their music at random on each PC, so the two PCs play different tracks that cannot be merged; turn the game’s music off on one PC if it sounds doubled. Simulator tests on recorded game audio measured about 23 dB reduction for ordinary speech, 3–7 dB for whispers and breaths, and 1.5–4.7 dB for copies playing 0.5–2% slower. Scored against Halo: Combat Evolved’s own sound files over 76 minutes of recorded co-op, 1.3.4 cut 3% of sounds only one PC played (7% before) and removed one copy of 68% of shared sounds (63% before). These are measurements, not a guarantee of complete duplicate removal.

[How mixing and duplicate detection differ](development.md#audio-routing)

</details>

<a name="features-devices"></a>

<details>

<summary>Fit the setup you actually use — Local-host play, monitor control, wired TV networking, desktop usability and clean installs</summary>

#### Play on one of the two co-op PCs

In Eclipse 1.3.7, the Windows or Linux PC running Eclipse can be one of the two co-op PCs. Its game runs on its own display, shown directly in its half of the Eclipse window; only the other PC is streamed. Move the mouse across the divider to control the other PC. Linux needs GNOME or KDE Plasma on Wayland for this mode; other desktops and X11 keep the older streaming-to-itself path. Controllers assigned to the other PC are kept away from this PC’s games. On Windows, Umbra 0.5.1 supplies the required driver and Eclipse offers to restart apps that already had the controller open. On Linux, Eclipse takes exclusive access to the controller without an extra driver; programs reading PlayStation or Switch devices directly can still see them, and Eclipse identifies those programs.

#### Choose what happens to remote monitors

Settings → Host → Computer’s monitor while streaming controls monitors for ordinary streaming. Co-op always leaves host monitors on, including the display of the PC running Eclipse.

![Eclipse Host Settings with the monitor choices open: Choose when starting a stream, Always off and Always on](../site/media/eclipse-host-monitor.webp)

#### Prefer the TV’s wired adapter

On webOS, the wired-network option identifies the active USB Ethernet adapter and asks a capable Umbra host to direct the session over that connection. Automatic mode uses the extension only when the host advertises it. Wi-Fi need not be disabled; this is not a guarantee for every adapter chipset. Known limitation: Umbra applies this route when its app starts and removes it when the app ends, so a paused co-op session keeps it; if the TV’s adapter is unplugged in between, that PC may not reach the TV until its Co-op Pane is quit.

#### A more usable desktop client

Keyboard shortcuts cover fullscreen, capture and stream controls; Windows remembers window position, size and maximisation. The right stick scrolls long menus and dialogs. Eclipse 1.3.7 adds platform-specific streaming tips on the connecting screen and in Settings, with Next tip and All tips.

#### Install, update and remove cleanly

Eclipse has a per-user Windows installer and a Linux Flatpak. The Windows installer needs no administrator access; co-op with this PC asks separately once per session. The SHIELD APK uses the project’s release key, so it updates an existing release install. Upgrades keep settings and pairings. Eclipse checks for updates once a day when the launcher opens and shows a dot in Settings → About, with What’s new and device-specific update instructions. It never interrupts a stream and can be turned off in About. Umbra 0.5.1 on Windows and 0.5.3 on Linux show update notices in the host web interface.

</details>

<a name="features-diagnostics"></a>

<details>

<summary>Reports that explain what went wrong — Client and host evidence, crash records and shareable bundles</summary>

#### Keep diagnostic logs, then Share logs

Enable logging in Settings → About, reproduce the issue and export a report. It includes build identity, platform capabilities, session statistics, settings, second-host information and logs from a capable Umbra host, rather than asking you to find each file separately.

![Eclipse About settings with the Keep diagnostic logs checkbox and the Share logs button](../site/media/eclipse-share-logs.webp)

#### Export from the device you are using

Windows saves a local bundle. Linux can also provide a temporary network download page, and webOS and the NVIDIA SHIELD let a phone or PC retrieve the report over the LAN. Crash, frozen-interface and unclean-exit records preserve useful evidence for the next start; they do not automatically repair the fault.

Known secret fields are redacted, but device names and network addresses can remain. Review a bundle before posting it publicly. A TV app that cannot stay open cannot serve its download page.

[Exact logging and export steps](installation.md#diagnostics)

</details>

Want the implementation details? The [Development guide](development.md) covers composition, reference-frame holds, buffering, build pipelines and the experiments that shaped them.
