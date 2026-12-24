<p align="center"><img src="site/assets/og-card.png" alt="Eclipse/Umbra — two PCs, one screen, with ordinary game streaming too" width="960"></p>

# Eclipse/Umbra Project Hub

## Two PCs. One screen. Couch co-op, re-engineered.

**Eclipse** is the client and **Umbra** is the host, for Windows and Linux. Use them for familiar one-PC remote game streaming—or combine two independent PCs into one side-by-side or stacked couch co-op view.

**Eclipse:** LG webOS · NVIDIA SHIELD · Windows x64 · Linux x86_64 &nbsp;|&nbsp; **Umbra:** Windows x64 · Linux x86_64

[Install Eclipse/Umbra](docs/installation.md) · [See how it works](#how-it-works) · [Open the project website](https://preceptorofmagic.github.io/Eclipse-Umbra-Project-Hub/)

[Project Hub](README.md) · [Installation Guide](docs/installation.md) · [Eclipse](docs/eclipse.md) · [Umbra](docs/umbra.md) · [Development](docs/development.md) · [Acknowledgements](ACKNOWLEDGEMENTS.md)

**Built from Moonlight and Sunshine, through Moonlight TV, Aurora and Apollo.** [See the creators and open-source projects that made this possible.](ACKNOWLEDGEMENTS.md)

Eclipse/Umbra’s additions use AI-assisted coding, including Claude and Codex. [How the project is developed.](docs/development.md#development-process)

<p align="center"><a href="https://preceptorofmagic.github.io/Eclipse-Umbra-Project-Hub/#showcase"><img src="site/media/eclipse-two-host.webp" alt="Two Halo players streamed from separate PCs side by side in Eclipse. Watch both co-op layouts with audio." width="800"></a></p>

<p align="center"><sub>Human-played Halo: Combat Evolved Anniversary on two Umbra hosts, streamed by Eclipse on Windows. Capture and trimming by Codex. Halo is a Microsoft game.</sub></p>

<!-- generated:release:start -->
## Latest release · 24 December 2026

**Eclipse 1.3.8 · Umbra 0.5.4 Windows / 0.5.3 Linux**

Choose what co-op opens on each PC, and set a PC’s volume while you stream from it. Co-op now works when one of the PCs has Intel graphics, instead of showing only the other PC. Umbra for Windows sets up reliably on PCs where it stopped before, and can repair a failed installation.

[Choose your setup](https://preceptorofmagic.github.io/Eclipse-Umbra-Project-Hub/setup.html#choose-setup) · [Co-op with this PC](docs/installation.md#coop-this-pc) · [Eclipse release notes](https://github.com/PreceptorOfMagic/Eclipse/releases/tag/eclipse-v1.3.8) · [Umbra Windows](https://github.com/PreceptorOfMagic/Umbra/releases/tag/umbra-v0.5.4) · [Umbra Linux](https://github.com/PreceptorOfMagic/Umbra/releases/tag/umbra-linux-v0.5.3)
<!-- generated:release:end -->

<a name="streaming-basics"></a>

## Your games run on your PC. Play where you want.

### What Moonlight and Sunshine do

[Moonlight](https://moonlight-stream.org/) is a client: it receives video and audio and sends your controls back. [Sunshine](https://github.com/LizardByte/Sunshine) is a host: it captures and encodes a gaming PC’s output. Games still run on your own hardware; this is not a cloud-game subscription or a game library.

Eclipse follows Moonlight → Moonlight TV → Aurora. Umbra follows Sunshine → Apollo: it is Apollo with the additions Eclipse needs for co-op, keeping other changes to a minimum. Apollo’s everyday host functionality remains the foundation. [How Umbra follows Apollo.](docs/umbra.md#apollo)

### What you need

- One Windows or Linux gaming PC running Umbra; two for two-host co-op.
- Eclipse on an LG webOS TV, an NVIDIA SHIELD TV, a Windows x64 PC or a Linux x86_64 desktop.
- A reachable home network, ideally wired, plus controllers or keyboard/mouse.
- Your games installed on each host and any accounts the games require.

You do not need a second client for the second player. A separate device hub is optional, not part of the standard installation.

Two PCs do not turn one single-player game into a shared multiplayer world. Each PC runs an independent session; the game itself decides whether those sessions can play together online or over a LAN.

<a name="how-it-works"></a>

## Start with one host. Add a second when the couch fills up.

Co-op is the defining addition, not a replacement for standard game streaming. Eclipse and Umbra retain the normal host pairing, app launching, video, audio and input experience expected from their Moonlight/Sunshine lineage.

### Standard streaming: one host → one client

Pair Eclipse with Umbra, choose a game or desktop, and stream to the TV or desktop client. Configure resolution, frame rate, bitrate, codec, HDR, audio and input according to the capabilities of the client, host and network.

- Remote game and desktop launch
- H.264 and HEVC; AV1 on compatible webOS paths, HDR where supported
- Gamepads, keyboard and mouse
- Performance overlay and session diagnostics

### Two-host co-op: what co-op means here

Choose two Umbra PCs for side-by-side or stacked co-op. On a TV or separate client, Eclipse receives both live sessions and routes each player’s controls to the correct host. Since 1.3.7, a Windows PC or a GNOME/KDE Plasma Wayland PC running Eclipse can also play its own half directly, streaming only the other PC.

- Two independently rendered games
- Side-by-side or top-and-bottom layouts
- Explicit Player 1 and input ownership
- Automatic compatible encoder selection

<a name="features"></a>

## Familiar streaming. More ways to play together.

The everyday capabilities come from Moonlight, Sunshine, Moonlight TV, Aurora and Apollo. Eclipse/Umbra builds on that work with coordinated two-host play, device routing and practical improvements. The [feature catalogue](docs/features.md) has the details:

- [The streaming foundation we keep](docs/features.md#the-streaming-foundation-we-keep) — your PC remotely, picture and sound controls, and the controls you already have.
- [Two independent PCs, one shared view](docs/features.md#features-coop) — both layouts, automatic desktops and compatible encoding.
- [One co-op session to manage](docs/features.md#features-session) — a shared bandwidth budget, pause, resume and quit.
- [Controls go to the right PC](docs/features.md#features-input) — remembered controllers, pane-aware pointing and Nintendo layouts.
- [Two games, with sound you control](docs/features.md#features-audio) — stereo mixing, speaker restoration and shared sounds played once.
- [Fit the setup you actually use](docs/features.md#features-devices) — local-host play, monitor control, wired TV networking, desktop usability and clean installs.
- [Reports that explain what went wrong](docs/features.md#features-diagnostics) — client and host evidence, crash records and shareable bundles.

Want the implementation details? The [Development guide](docs/development.md) covers composition, reference-frame holds, buffering, build pipelines and the experiments that shaped them.

<a name="showcase"></a>

## Watch Halo co-op in both layouts.

Watch human-played Halo: Combat Evolved Anniversary on two Umbra hosts, streamed together by Eclipse on Windows:

- [Vertical split — side by side, 1:10 with audio](https://preceptorofmagic.github.io/Eclipse-Umbra-Project-Hub/#halo-vertical): island arrival and beach combat, ending at a lull in the action. Slight audio glitches during the opening come from the co-op audio feature, which needs further tuning.
- [Horizontal split — stacked, 1:25 with audio](https://preceptorofmagic.github.io/Eclipse-Umbra-Project-Hub/#halo-horizontal): a separate run, from island arrival to the cleared beach and checkpoint.

Both are continuous excerpts recorded on 8 October 2026. PC1 runs Eclipse and streams PC2 and VEGA. Videos load only when you choose to play them.

<a name="system-map"></a>

## Cross-vendor co-op needs both ends of the connection.

Two independently encoded streams cannot always be joined safely when the hosts use different GPU vendors. Eclipse and Umbra are developed together so the client can request a compatible co-op mode and the host can use the custom encoder path and stream contract it requires.

| Gaming PCs → Umbra hosts | Shared display → Eclipse client | Players → one couch |
|---|---|---|
| Capture each game, choose a compatible hardware or custom co-op encoder, and send two independent sessions. | Negotiates the co-op contract, composes the panes, mixes or selects audio, and keeps input ownership separate. | Each player controls their own PC while both games appear on one television or desktop display. |

The work was kept as a coordinated client-and-host project because broad co-op compatibility required changes on both sides. Anyone is welcome to adapt the functionality for Aurora, Apollo, or any other Moonlight/Sunshine fork.

<a name="status"></a>

## What has been tested—and what still needs your hardware.

The table separates working targets from combinations that have actually been exercised. A supported code path is not the same as a promise that every TV, OS, GPU and driver combination has been verified.

The matrix below records the earlier October coverage. For 1.3.7, co-op with this PC was additionally exercised on Windows and on Ubuntu 26.04 with GNOME 50 and KDE Plasma 6.6. The TV used a beta build; the final TV and SHIELD packages were not stream-tested. Umbra Linux 0.5.3 retains 0.5.2’s streaming code; some current HDR extras are unavailable or have only automated tests at their new package versions. [Current co-op coverage](docs/installation.md#coop-this-pc) · [Current HDR extras](docs/installation.md#umbra-linux-hdr).

Compatibility and test coverage as of October 2026:

| Area | Tested hardware / software | Result | Coverage gap |
|---|---|---|---|
| LG webOS client | LG G5, webOS 26 (11.2.0 / firmware 43.21.77), wired through a UE300 USB Ethernet adapter | **Tested.** Standard streaming and the two-host co-op path run on the project television. | Other LG models, SoCs, decoder combinations and earlier/later webOS releases need community testing. |
| Windows client | Windows 11 x64 on the Radeon RX Vega test PC; D3D11VA hardware decode | **Tested.** Standard and co-op sessions, diagnostics and recovery have been exercised. | Windows 10, Windows on ARM, Intel-only clients, other GPU generations and broader decoder/driver combinations remain unverified. |
| Linux client | x86_64 Ubuntu 26.04 on one PC at the TV: AMD Radeon RX Vega (VA-API; GNOME, KDE Plasma on Wayland and X11) and NVIDIA RTX 2060 SUPER (NVDEC; GNOME). Flatpak install also on Ubuntu, Fedora 44, openSUSE Tumbleweed, Arch and Debian 13 under WSL | **Tested.** 4K60 streams with no lost packets and two-PC co-op on both cards, with development builds of the 1.3.6 Linux changes. | Intel graphics, NVIDIA on KDE Plasma or X11, and wlroots desktops such as Hyprland are untested. |
| NVIDIA SHIELD client | NVIDIA SHIELD TV (2019), SHIELD Experience 9 / Android 11 | **Tested.** Standard streaming and two-host co-op, with the SHIELD remote and Xbox and Nintendo Switch Pro controllers. | Other SHIELD models need community testing. Other Android TV and Google TV devices are untested and unsupported. Co-op sound runs about 35 ms later than on the other clients for now. |
| Umbra hosts | Windows 11 x64; NVIDIA RTX 4070, RTX 3070, RTX 2060 SUPER and AMD Radeon RX Vega systems. Windows 10 22H2; NVIDIA RTX 2060 SUPER and Intel HD 615 | **Tested.** Single-host streaming and host diagnostics work across the project systems. | Windows Server, Windows on ARM, newer Intel graphics and newer AMD generations need coverage. |
| Umbra Linux hosts | Flatpak with KDE Plasma and GNOME on Wayland on Ubuntu 26.04 and 26.10, Fedora 44 and 45 and openSUSE Tumbleweed (AMD Radeon RX Vega, Umbra 0.5.2); Ubuntu 26.04 also on an NVIDIA RTX 2060 SUPER (Umbra 0.5.1) | **Tested.** Ordinary streaming, a virtual display for each stream, co-op with a Windows host, and HDR with the KWin/Mutter extras. The only AMD card tested, a 2017 RX Vega, is limited by its encoder (about 60 fps at 4K, the same on Windows); its age is the likely limit. | Other distributions and desktop versions (Arch Linux and CachyOS: the test PC cannot start them with its Secure Boot setup), NVIDIA with Umbra 0.5.2, newer AMD GPUs, Intel GPUs, multi-GPU PCs and two Linux hosts in one co-op session. X11 desktops stream only (no co-op or HDR); wlroots desktops and COSMIC are unsupported. |
| NVIDIA + NVIDIA co-op | RTX 4070 + RTX 3070, Windows 11; 10-bit HEVC/HDR path | **Measured.** Two-host co-op has been used and measured on the primary rig. | Other NVIDIA architectures, driver branches, resolutions and refresh rates need reports. |
| NVIDIA + AMD co-op | RTX 4070 / RTX 3070 + Radeon RX Vega, Windows 11; custom GPU HEVC co-op path | **Measured.** Live mixed-vendor co-op has been demonstrated. | Fast-motion image quality and high-bitrate stability remain active work. Newer AMD encoders, HDR and longer sessions need coverage. |
| AMD + AMD co-op | No second AMD host is available on the project rig | **Needs testing.** The code path exists but this pairing has not been run on two physical AMD hosts. | AMD × AMD is a priority community test, especially RDNA-era GPUs and HDR-capable hardware. |
| Intel and mixed Intel co-op | Intel HD 615 (Windows 10, Umbra 0.5.4) + RTX 4070 (Windows 11); custom GPU HEVC co-op path | **Tested.** Both halves are joined, and disconnecting and resuming works. The HD 615 manages about 10 pictures per second for half of a 1080p screen, too slow to play. | Newer Intel graphics, Intel × Intel and Intel × AMD reports are needed. |

### Try it outside the tested matrix.

If something fails, open an Eclipse or Umbra issue—or reply in the project’s community thread—with the exact OS, GPU, driver, client and display. [Eclipse’s Share logs feature](docs/installation.md#diagnostics) packages system capabilities, settings, session events, performance totals, host logs and crash or unclean-exit records so a report can be investigated without guesswork. Review the bundle for personal information before attaching it.

[Report an Eclipse issue](https://github.com/PreceptorOfMagic/Eclipse/issues/new/choose) · [Report an Umbra issue](https://github.com/PreceptorOfMagic/Umbra/issues/new/choose)

<a name="timeline"></a>

## The route was not a straight line.

The useful history includes the dead ends. These are dated outcomes from project records, not fresh reproductions of every experiment. Credit is attached to documented contributions; where the record does not establish who first proposed an idea, the account does not invent an author. The [detailed history](docs/development.md#detailed-history) goes a level deeper, step by step.

<a name="history-first-path"></a>

<details>

<summary>22–30 July · Finding the core path — Dual decoding, the half-stream proposal and the header-alignment breakthrough</summary>

### 22 July · Building on existing clients and hosts

The Eclipse modification record begins with Aurora and Moonlight TV, rather than a new client from scratch. The goal was two independently running PCs on one TV while retaining normal streaming. Sunshine and Apollo provided the host foundation.

### 25–30 July · Two decoders were not a complete display solution

Early probes appeared to grant a second decoder, then suggested only one was usable. Further AI-led investigation corrected that conclusion: two decoders could survive together at a smaller combined workload. The unresolved obstacle was obtaining two usable native-app display/sink paths. The outcome was not “LG TVs physically have one decoder”; it was that this route did not yield the required composition/display solution.

### 28 July · PreceptorOfMagic proposes joining halves before decoding

The pivotal suggestion was for each PC to send its own half-picture and for the client to join the two into one decodable picture. Both PCs would keep their direct connection to the TV, without relaying one through the other. AI implementation first proved compatible-slice splicing from full-size source streams; true pane-sized host desktops followed.

### 28–30 July · Cropping is not a half-sized desktop

Early versions selected regions of full-resolution desktops and used blanking overlays. PreceptorOfMagic noticed the missing taskbar and pushed for Windows itself to see the pane-sized desktop. The implementation moved to half-height encoding, rewritten composite dimensions and relocated slice data, so the game and desktop could fit the visible pane.

### 29 July · A misleading codec error turns out to be bit alignment

Inserting a slice address shifted the header length and displaced entropy-coded payload, producing apparent QP/decode errors. AI diagnosis and implementation repaired complete-header parsing and byte alignment before copying the original payload. Component decoding then validated the rewrite. That was a structural proof, not yet proof of sustained live co-op.

<!-- activity:history-first-path:start -->
**Behind the build · 22–30 July 2026**

- **User prompts:** 53
- **Tokens processed:** 412,175,826
- **Models:** `claude-opus-4-8`, `claude-opus-5`

These numbers are incomplete because some records from this period were deleted.
<!-- activity:history-first-path:end -->

</details>

<a name="history-timing"></a>

<details>

<summary>Late July–August · Learning to preserve time and references — Ghosting, role reversal, queues, holds and corrected measurements</summary>

### Late July–early August · A still pane is not a reusable packet

Predictive pictures exposed why arbitrary drops or repeats were unsafe. Reapplying residuals could corrupt a held pane, while omitting a reference picture broke later prediction. Sequence tracking, bounded buffering, bootstrap/keyframe handling and synthetic all-skip holds became core architecture rather than optional smoothing.

### 3–4 August · Swapping primary hosts changes the fault

User observations during role swapping exposed a scheduling asymmetry: a slower or static primary did not drain a faster peer often enough. A deeper queue stored increasingly old content; high host floors produced more duplicates. The design direction changed to an independent composite picture count and extra catch-up pictures that advance the queued pane while safely holding the other. The initial design note was not itself an implementation result; current code supplies bounded catch-up paths, explained in the Development guide.

### Early August · AI conclusions needed retraction, not decoration

Some apparently successful tests had invalid inputs; a separate frame-extraction error made a correct hold look degraded. Fresh live capture and frame-accurate comparison reversed those findings. The improvement was methodological as well as technical: verify the actual input, the displayed picture and the effect of a setting instead of accepting healthy counters or a plausible explanation.

<!-- activity:history-timing:start -->
**Behind the build · 25 July–31 August 2026**

- **User prompts:** 286
- **Tokens processed:** 2,676,527,028
- **Models:** `claude-haiku-4-5-20251001`, `claude-opus-4-8`, `claude-opus-5`, `claude-sonnet-5`

These numbers are incomplete because some records from this period were deleted.
<!-- activity:history-timing:end -->

</details>

<a name="history-cross-vendor"></a>

<details>

<summary>Late August–16 September · The cross-vendor detour — Native HEVC mismatch, the abandoned AVC route and a shared encoder</summary>

### 30 August · Healthy counters, wrong picture

The investigated NVIDIA HEVC output used 32×32 coding-tree blocks while the AMD native output used 64×64. Their pane data could not simply share one composite picture’s structures. This explained a grey peer pane despite apparently healthy receive/decode counters. The finding applied to those native outputs, not to all possible AMD/NVIDIA co-op.

### Late August–15 September · AVC was explored, not casually dismissed

AVC’s fixed macroblock geometry offered a way around the HEVC block-size mismatch. A small side-by-side proof worked, but target-size composition met the tested NVIDIA encoder’s slice-count ceiling. Other parameter-compatibility and presentation problems followed. Later live controls showed stale content even without AMD or synthetic holds, invalidating explanations that blamed those alone.

The experimental co-op AVC route was retired on 16 September. The lesson was not that AVC can never express this layout, nor a universal decoder frame-rate limit. This implementation path did not meet the target constraints.

### 15–16 September · Keep the direct architecture; control both encoders

AI audits of vendor APIs and existing implementations did not produce a small native compatibility fix. With the user’s direct-host/no-relay requirement intact, work returned to HEVC: keep the established native NVIDIA-pair route, and use a shared programmable encoder on both hosts for affected pairings. Host prediction and client composition stayed separate responsibilities. This solution builds on upstream codec work, including x265.

<!-- activity:history-cross-vendor:start -->
**Behind the build · 18 August–16 September 2026**

- **User prompts:** 491
- **Tokens processed:** 4,403,521,774
- **Models:** `claude-haiku-4-5-20251001`, `claude-opus-4-8`, `claude-opus-5`, `claude-sonnet-5`, `gpt-6-astra`

These numbers are incomplete because some records from this period were deleted.
<!-- activity:history-cross-vendor:end -->

</details>

<a name="history-gpu"></a>

<details>

<summary>16–29 September · Correct bytes were only the start — Parallel CABAC, integration failures, quality work and rollbacks</summary>

### 16 September · An AI algorithmic contribution changes the GPU path

A correct but largely serial GPU CABAC port took tens to hundreds of milliseconds in component tests. The AI-developed context-grouping and finite-state-scan approach changed the algorithm rather than merely tuning that serial port. Predicted-frame CABAC fixtures reached roughly 1–2 ms with exact reference bytes. This was meaningful component progress, not an end-to-end latency claim.

### 16–18 September · Integrating a real encoder exposes new failures

Residual coding, transforms, quantisation, reconstruction, budgeting and live host capture were brought together. Tests then found capture-size mismatches, rough fine detail, stacked-layout failures, bitrate bursts and quantisation limits. PreceptorOfMagic rejected a special fixed frame-size ceiling; subsequent work returned budgeting to the requested bitrate and improved adaptive quantisation. Direction-setting and implementation both mattered.

### 17–29 September · Roll back a regression, keep the remaining problem visible

An extra quantisation attempt in one revision raised worst-case encode time and produced visible hopping. Rolling it back removed that symptom. Later lowering the QP floor improved some light static, but motion-related QP jumps remained in both older and newer versions. Cross-vendor composition had become real; native-encoder quality and performance parity had not been established.

<!-- activity:history-gpu:start -->
**Behind the build · 16–29 September 2026**

- **User prompts:** 215
- **Tokens processed:** 4,410,273,647
- **Models:** `claude-opus-5`, `claude-opus-5-5`, `claude-sonnet-5`, `gpt-5.6-sol`, `gpt-6-astra`
<!-- activity:history-gpu:end -->

</details>

<a name="history-product"></a>

<details>

<summary>Late September–October · Making it usable and maintainable — Desktop clients, a firmware crash, automatic setup, the thin Apollo fork, the first public releases, Umbra on Linux and Eclipse on the NVIDIA SHIELD</summary>

### Late September · Desktop clients and session recovery

Windows and Linux client work exercised mixed-vendor co-op beyond the TV. Packaging moved toward a portable Linux baseline and staged Windows dependencies. Local-host input/focus, resume, audio-endpoint restoration and shareable diagnostic bundles addressed everyday failures around the stream itself. WSL and container coverage remained distinct from native Linux driver validation.

### 26 September · A firmware update exposes a symbol collision

On webOS 26, first-stream media-plugin scanning resolved a library call to the application’s exported `g_log` data symbol. AI-led diagnosis identified that collision; renaming the symbol and adding a post-link export guard addressed the specific crash. The new test lesson was to exercise first use after install/firmware changes, not only repeated launches. This did not close every unrelated stream-start fault.

### Late September–3 October · Co-op becomes a coordinated launch

The built-in pane, capability-based encoder selection and divided default bitrate replaced manual host edits. Resume and Quit gained two-host semantics. Umbra’s branding and changes were then isolated into a smaller Apollo delta, preserving upstream documentation, translations and maintained everyday functionality instead of duplicating them.

### Early October · Smaller features and the passive audio gate

Remote-monitor choices, remembered input assignments, Nintendo mapping, remote-device filtering, wired-TV routing and richer logs made the app fit more real setups. Duplicate-audio work explored several filtering strategies before settling on a passive gate, now the default way shared sounds are played once.

### 6–10 October · Keeping the second PC’s sound in step

Player 2’s sound had been drifting behind; batching its audio messages fixed the backlog, and a receiver that discarded the start of each stream was corrected. The shared-sound filter gained Accurate, Fast and Off choices.

### 10 October · First releases, and the first public one

Eclipse and Umbra were packaged for the first time. Same-day updates kept settings and co-op working after an LG TV restarts, following an audit of every place the TV app keeps files. Scoring the shared-sound filter against Halo’s own sound files led to guards that keep sounds only one PC played. Eclipse 1.3.4 became the first public release.

### 11 October · Umbra (Vibepollo)

Umbra’s additions were merged into Vibepollo 2.0.0, Nonary’s AI-enhanced version of Apollo, and released as Umbra (Vibepollo) 2.0.0-umbra.1 for people already using Vibepollo. It was installed and tested on the project’s PCs.

### 11–14 October · Umbra on Linux

Umbra for Linux became one Flatpak for KDE Plasma and GNOME on Wayland, with a virtual display for each stream and co-op alongside a Windows host. Small KWin and Mutter patches add HDR to those virtual displays. On a 2017 AMD Radeon RX Vega, keeping frames on the GPU raised 4K from about 13 fps to the card’s own encoder limit. Umbra 0.5.1 for Linux was released.

### 14–22 October · Eclipse on the NVIDIA SHIELD

Eclipse was ported to Android TV and tested on an NVIDIA SHIELD TV: the same client with Android’s own video decoder, the TV remote and co-op in both layouts. Two fixes made there, the controller mouse in co-op and the hold-Start wheel, came to every platform in Eclipse 1.3.5. On 22 October the port itself was released as part of Eclipse 1.3.5: a signed APK for the NVIDIA SHIELD TV.

### 15 October · Umbra 0.5.2 for Linux

Umbra 0.5.2 for Linux added KDE Plasma 6.7 and prebuilt HDR extras for seven distributions, each a download of its own on the Hub. Flatpak 1.18.4, a security update, had stopped exporting the desktop-file setting KDE checks before it lets an app create displays; Umbra now restores it. Before release it was tested on one PC on five distributions, with and without each HDR extra.

### 22 October · Eclipse 1.3.5

An older LG TV refused to install Eclipse 1.3.4 with error -5. Every file inside the 1.3.4 TV package was dated 1 January 1970, a fault reported to make older LG TVs refuse a package; 1.3.5 packages carry real dates. The release also brings controller-mouse fixes from the SHIELD port to every platform: in co-op the controller’s pointer crosses to the other PC like the Magic Remote’s, and on Windows and Linux a fully pulled trigger now clicks. Holding Start opens a shortcut wheel, and Windows and Linux get the Eclipse tile as their icon. The same release now also carries the first Eclipse for the NVIDIA SHIELD.

<!-- activity:history-product:start -->
**Behind the build · 23 September–22 October 2026**

- **User prompts:** 751
- **Tokens processed:** 11,615,264,672
- **Models:** `claude-opus-4-8`, `claude-opus-5`, `claude-opus-5-5`, `claude-sonnet-5`, `claude-sonnet-5-5`, `gpt-5.6-sol`, `gpt-6-astra`
<!-- activity:history-product:end -->

</details>

<a name="history-this-pc"></a>

<details>

<summary>23 October–16 November · Co-op from the PC you play on — Eclipse 1.3.6, controllers that belong to one PC, this PC’s half running locally on Windows and Linux, an update notice and Eclipse 1.3.7</summary>

### 24 October · Eclipse 1.3.6

Eclipse for Linux became a Flatpak, like Umbra for Linux: one bundle for any x86_64 distribution, which keeps the settings and pairings of the earlier tarball. On a PC at the TV, 4K streams with AMD graphics had been losing about a quarter of their video packets, because each picture was copied back from the graphics card on the thread that receives the stream; pictures now go straight to the screen, and the loss is gone on Wayland and X11. Co-op on Linux no longer falls back to software decoding at the start, and plays through PulseAudio without crackle. On every platform, an app’s menu left open through a refresh of the app list no longer starts a different app.

### 3–10 November · One PC streaming its own half to itself

When the PC running Eclipse was also one of the two co-op PCs, it streamed its own half to itself through Umbra. A controller given to the other PC still reached this PC’s games, so Eclipse began hiding such controllers with HidHide and naming the programs that already had them open. A live session on 10 November showed the limits of that design: a game started as administrator opened across both halves, out of Eclipse’s reach, and the pointer kept slipping onto the virtual display. PreceptorOfMagic asked for this PC to run its half locally instead, without pairing with itself.

### 10 November · Waiting for the second PC

A co-op start failed when the second PC took more than about 8 seconds: Eclipse waited for it inside the first PC’s video setup and sent no video pings meanwhile, so the first PC dropped the session. Eclipse now waits beside the first stream, asks after 20 seconds whether to keep waiting, and gives up after a minute.

### 10–13 November · This PC’s half runs locally

On Windows, Eclipse now adds a virtual display of its own for this PC’s games and shows it in its half; only the other PC is streamed. That removes the capture, encode and decode of this PC’s half. A first probe had the display up in 125 ms at the requested 1280×1440 and 165 Hz, captured at about 164 pictures per second, and the first side-by-side session ran on 11 November. Fixes followed for the pointer crossing the divider, a single administrator prompt per session, and Windows minimising Eclipse on Alt+Tab, which was traced to SDL’s key handling.

### 13–14 November · An update notice and streaming tips

Eclipse checks the Project Hub’s list of releases once a day and puts a dot on Settings when a newer version is out; Umbra’s web interface does the same. 82 streaming tips, chosen for each platform and ranked so the most useful come first, replaced the four old ones, and a stream now takes up to 16 controllers.

### 14–15 November · Linux, on GNOME and KDE Plasma

On Linux, this PC’s half became a virtual monitor created through the desktop’s own screen-sharing interfaces, with the pointer handed across the divider through the input-capture portal. Eclipse takes controllers given to the other PC for itself, so this PC’s programs no longer read them. GNOME 50.1 crashed when the virtual monitor was removed with the pointer on it, so Eclipse moves the pointer back first. Release testing also caught a freeze at “Checking…” when starting co-op on Linux and a Windows launcher left half-drawn after a screen-mode change.

### 15 November · Eclipse 1.3.7, Umbra 0.5.1 and Umbra 0.5.3 for Linux

Eclipse can now run on one of the two co-op PCs: on Windows, and on Linux with GNOME or KDE Plasma, that PC’s half runs locally on a display of its own instead of being streamed to itself, and only the other PC is streamed. The mouse crosses between the halves at the divider, and controllers given to the other PC are kept away from this PC’s games. Eclipse also tells you when a new version is out, shows streaming tips and takes up to 16 controllers per stream. The Linux tarball is no longer published; the Flatpak is the Linux package. Umbra 0.5.1 for Windows installs HidHide, which this mode uses on Windows; Umbra 0.5.3 for Linux adds the update notice. Umbra (Vibepollo) 2.0.0-umbra.2 was held back, because installing HidHide from inside its Windows Installer package failed.

<!-- activity:history-this-pc:start -->
**Behind the build · 23 October–16 November 2026**

- **User prompts:** 344
- **Tokens processed:** 2,395,374,457
- **Models:** `claude-fable-5-2`, `claude-opus-5-5`
<!-- activity:history-this-pc:end -->

</details>

<a name="history-intel"></a>

<details>

<summary>December · A report from Windows 10 and Intel graphics — Setup failures, co-op with Intel graphics, choosing the co-op app and volume while streaming</summary>

### 24 December · Eclipse 1.3.8 and Umbra 0.5.4 for Windows

A user’s report led to this release: Umbra 0.5.1 would not install on their Windows 10 PC, and co-op showed only one of their two PCs. The setup messages could be reproduced only with Windows Management Instrumentation switched off, so setup no longer uses it for Umbra’s service, and it can repair a failed installation. Co-op with one Intel PC could not join the two halves and said nothing; the shared encoder now accepts Intel, and Eclipse says why when a start fails. New in Eclipse: choosing the app co-op opens on each PC, and setting a PC’s volume while streaming from it.

</details>

## Eclipse and Umbra

### Eclipse · client

Install on the television or computer where you want to play. Pair it with one Umbra host for regular streaming or two for co-op. [Explore Eclipse →](docs/eclipse.md)

### Umbra · host

Install on each Windows or Linux gaming PC. Apollo supplies the everyday host experience; Umbra keeps other changes to a minimum while adding the encoder and session behaviour required by Eclipse co-op. A newer [Umbra (Vibepollo)](docs/umbra.md#editions) version carries the same additions on Vibepollo. [Explore Umbra →](docs/umbra.md)

<a name="questions"></a>

## Before you install.

### Can I just stream one PC?

Yes. Regular streaming is a first-class mode: pair, choose an app, play. Resolution, frame rate, bitrate, codec, audio and input remain configurable. Hardware capabilities determine available codecs, HDR and performance.

### Do I need Umbra for co-op?

Use matching Eclipse and Umbra releases on both hosts for the coordinated co-op mode. Regular Moonlight-compatible streaming does not imply that another host supports the custom co-op encoder contract.

### Does it cost anything?

The project is free and open source. You provide the gaming PCs, display, network and games.

### What does a working result mean?

The status table records the project’s actual rigs, not a guarantee across all hardware. At high resolutions Windows frame readback can limit presentation, and custom-encoder motion quality is still being improved. Start with a normal stream and report your exact setup.

[![Buy me a coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=PreceptorOfMagic&button_colour=BD5FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/PreceptorOfMagic)

[Eclipse/Umbra licence & notices](LICENSES.md) · [GPL-3.0](LICENSE.txt) · Code signing policy: [Eclipse](https://github.com/PreceptorOfMagic/Eclipse/blob/main/CODE_SIGNING_POLICY.md) · [Umbra](https://github.com/PreceptorOfMagic/Umbra/blob/release/umbra-0.5/CODE_SIGNING_POLICY.md) · Visits are counted without cookies: [what is counted](analytics/README.md)
