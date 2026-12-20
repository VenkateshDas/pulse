<div align="center">

<img src="assets/logo-readme.png" width="112" alt="Pulse logo" />

**Native macOS system monitor — CPU, memory, disk, network & battery in one menu bar app.**

[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-blue?logo=apple&logoColor=white)](https://github.com/VenkateshDas/pulse/releases)
[![Swift 6](https://img.shields.io/badge/Swift-6-orange?logo=swift&logoColor=white)](https://swift.org)
[![Release](https://img.shields.io/github/v/release/VenkateshDas/pulse?label=release)](https://github.com/VenkateshDas/pulse/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[**Website**](https://venkateshdas.github.io/pulse/) · [**Download for Mac →**](https://github.com/VenkateshDas/pulse/releases/latest)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="landing/assets/pulse-demo-home-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="landing/assets/pulse-demo-home-light.svg" />
  <img src="landing/assets/pulse-demo-home-dark.svg" width="820" alt="Pulse Home interface preview (sample demo data)" />
</picture>

</div>

---

> [!WARNING]
> **Work in progress.** Pulse is under active development — expect rough edges, bugs, and breaking changes. Feedback welcome.

> **Beta note:** Pulse is ad-hoc signed, with no notarization or signing secrets configured yet. Releases are unsigned DMGs — Gatekeeper blocks them on other Macs (see Install below).

---

## Features

- **Monitoring & Diagnosis:** One-line diagnosis verdict identifying culprit processes ("Chrome high CPU"), 0–100 Health Score (CPU, memory, disk, thermal), configurable native menu-bar stats (CPU %, memory %, temp, battery %), per-core CPU heatmap, **Simple / Pro** display modes, and 4 built-in theme presets (Precision, Midnight, Contrast, Slate).
- **Storage & Safe Cleanup:** Unified Disk view with treemap **Map**, **Hidden Space** discovery (Xcode DerivedData/simulators, Docker/OrbStack, dev caches, old Downloads), safety-graded **Reclaim**, per-folder daily **Growth** tracking, **"Can I delete this?"** live-handle verdicts, **Trash**, and **Optimize** (including a "we refuse these 5 risky ops" trust panel).
- **App Uninstaller & Orphans:** Drag-and-drop leftover detection graded by confidence (bundle-ID, vendor/name, review-only), receipt summary, and orphan scanning for launch agents/daemons pointing to missing binaries.
- **Battery, Network & Displays:** 7-day weighted "Top Energy Consumers" attribution per unplugged session, real-time Wi-Fi health & speed tests (SSID, channel, band, signal score), and unified built-in/external monitor brightness routing with sub-zero dimming.
- **Timeline & Dev Mode:** Daily health journal (disk growth, battery sessions, sustained-CPU anomalies — no momentary-spike noise) plus a process-level Dev Mode sampler with µs-resolution CPU accounting.
- **Safety & Low Overhead:** Reversible by default — all removals go to Trash with a 30-day **Undo history** (`~/Library/Application Support/Pulse/`), 5 configurable global hotkeys, and a single shared sampling loop (~0.1% CPU, ~110–120 MB RSS).

## Install

### Download (recommended)

1. [Download the latest `.dmg`](https://github.com/VenkateshDas/pulse/releases/latest)
2. Open DMG → drag **Pulse** to Applications → **eject the DMG**
3. First launch — the build is not notarized, so macOS blocks it. Two ways through:

   **Terminal (reliable on all versions, incl. macOS Sequoia 15):**
   ```sh
   xattr -cr /Applications/Pulse.app
   open /Applications/Pulse.app
   ```

   **Or via System Settings:** double-click Pulse → click **Done** on the
   "not opened" dialog → **System Settings → Privacy & Security** → scroll to
   **Security** → **Open Anyway** → authenticate.

> On **macOS Sequoia (15)** the old "right-click → Open" bypass was removed —
> use one of the two methods above. Run `xattr` on the copy in `/Applications`
> (not the one inside the mounted DMG), or it won't take.
>
> A **notarized** build (no warning at all) is published once Apple Developer
> signing secrets are configured — see [CONTRIBUTING.md](CONTRIBUTING.md#releases-cd).
> MDM-managed work laptops may require notarization and/or IT to allowlist
> `com.pulse.app`.

### Build from source

**Requirements:** macOS 14+, Xcode Command Line Tools

```sh
xcode-select --install          # if not already installed

git clone https://github.com/VenkateshDas/pulse
cd pulse/pulse
make bundle                     # → pulse/dist/Pulse.app
open dist/Pulse.app
```

## Architecture

| Module | Role |
|--------|------|
| `Sources/PulseKit` | UI-free data collection core. CPU, memory, disk, network, battery, processes. Reads kernel APIs directly — zero subprocess calls. |
| `Sources/CPulse` | C shim bridging `libproc.h` to Swift. |
| `Sources/Pulse` | SwiftUI app — menu bar extra + multi-pane dashboard (HALO design system). |
| `Tests/PulseKitTests` | Swift Testing suite for the collection core. |

## Performance

One shared sampling loop feeds all views. Opening more panes never adds samplers.

| Scenario | CPU | RSS |
|----------|-----|-----|
| Menu bar only | ~0.1% | ~110 MB |
| Dashboard open | ~0.1–0.5% | ~120 MB |

Measured on Apple M2. CPU is the headline number — Pulse holds ~0.1%, so it
ranks at the *top* of a CPU-sorted process list only because everything else on
an idle machine is also near zero; it is not consuming meaningful CPU.

RSS is dominated by the SwiftUI/AppKit/Charts/Metal frameworks, which every
SwiftUI app links — Pulse's own retained data is a few hundred KB (all history
buffers are bounded ring buffers). A lower number isn't reachable without
dropping SwiftUI Charts.

## Build commands

```sh
make build      # debug build
make test       # run test suite
make run        # run from terminal
make bundle     # → pulse/dist/Pulse.app (ad-hoc signed)
make dev-cert   # one-time: stable local signing so TCC grants survive rebuilds
make dmg        # → pulse/dist/Pulse-x.y.z.dmg
```

> **Testing permission-gated features locally (App Uninstaller).** `make bundle`
> ad-hoc signs, which gives the app a new code hash every rebuild — macOS then
> drops any Full Disk Access / App Management grant you made. Run `make dev-cert`
> **once** to create a stable self-signed identity so a granted permission
> persists across rebuilds. To trash an App-Store / root-owned bundle, Pulse
> asks Finder via Apple Events (in-process, no shell), so the first uninstall
> prompts for "control Finder" and, for root-owned apps, an admin password —
> exactly like a manual drag-to-Trash.

## Contributing

Bug reports and feature requests welcome — open an [issue](https://github.com/VenkateshDas/pulse/issues).

Pull requests: open an issue first to discuss the change, then submit a PR against `main`.

## License

MIT — see [LICENSE](LICENSE).
