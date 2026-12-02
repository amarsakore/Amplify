# Amplify

A small macOS menu bar app that boosts your Mac's volume beyond 100% and lets you switch output devices. It's styled like the Control Center Sound module, with native Liquid Glass on macOS 26 and the standard frosted panel on earlier versions.

<p align="center">
  <img src="docs/panel.png" width="259" align="top" alt="Amplify panel: volume slider with booster toggle, output device and Sound Settings">
  <img src="docs/settings.png" width="259" align="top" alt="Amplify panel with settings open: Start at Login and Booster Strength 125–200%">
</p>
<p align="center"><sub>Left: the panel. Right: with the gear menu open.</sub></p>

- **No driver to install.** Uses Apple's own Core Audio process taps.
- **Low latency.** Adds about 15 ms, even on Bluetooth earbuds.
- **Loud without distortion.** A look-ahead limiter turns peaks down before they can clip.
- **Light.** 0% CPU when idle, 0.2–0.6% of one core while boosting, 29 MB of memory, 275 KB download.

## Features

- **Volume slider** with a one-tap **booster** toggle beside it
- **Booster remembered per output device** (e.g. on for the MacBook speakers, off for earbuds)
- **Booster strength**: 125%, 150%, 175% or 200% (each step is stronger than its label: 1.5×, 2×, 2.5×, 3×)
- **Output switcher** for speakers, headphones and AirPlay (virtual devices like BlackHole are hidden)
- **Start at Login** and booster strength in the gear menu

## Requirements

- macOS 14.2 (Sonoma) or later, the first release with Core Audio process taps
- Apple silicon or Intel (universal app)

Liquid Glass is used on macOS 26 (Tahoe) and later. Older versions get the system's frosted popover material.

## Install

1. Download `Amplify.zip` from [Releases](../../releases) and unzip it.
2. Move `Amplify.app` to `/Applications`.
3. The app is not notarized. The first time, either right-click it and choose **Open**, or run:
   ```bash
   xattr -dr com.apple.quarantine /Applications/Amplify.app
   ```
4. Click the speaker icon in the menu bar. When you first turn the booster on, allow **audio capture**. Amplify needs it to boost the audio playing on your Mac.

Right-click the menu bar icon for Launch at Login and Quit.

## How it compares

Most volume boosters on macOS work in one of two ways. Amplify uses a third.

|  | Virtual audio driver | Simple process tap | **Amplify** |
|---|---|---|---|
| Install | Audio driver (HAL plug-in) in `/Library/Audio/Plug-Ins`, needs an admin password | Nothing extra | **Nothing extra** |
| Extra devices in Sound settings | Yes, you play into the virtual device | No | **No** (tap and aggregate are private) |
| How audio is routed | You switch your output to the virtual device, which forwards to the real one | Tap + an aggregate device containing the real output | **Tap in its own aggregate, played directly to the real output** |
| Added delay on Bluetooth | Depends on the driver's buffering | **~197 ms** (measured) | **~15 ms** (measured) |
| Loud parts at high boost | Depends on the app | Clip if the gain is just multiplied | **Look-ahead limiter, peaks held under −1 dBFS** |
| When boost is off | Audio still passes through the driver | Usually still running | **Nothing tapped or processed** |

The ~197 ms figure comes from measuring Amplify's own first version, which used the common tap + aggregate setup described below.

## Technical details

### Audio pipeline

```mermaid
flowchart LR
    A[Apps playing audio] --> B[Output device mix]
    B -- process tap, original muted --> C[Tap-only private aggregate<br/>IO callback 1]
    C -- push --> D[(Lock-free FIFO<br/>16,384 frames)]
    D -- pull --> E[IO callback 2 on the real output<br/>gain → limiter → soft clip]
    E --> F[Speakers / headphones]
```

1. **Tap.** `CATapDescription(excludingProcesses:deviceUID:stream:)` taps everything playing on the current output device, except Amplify itself. `muteBehavior = .muted` silences the original, so you only hear the boosted copy.
2. **Capture.** The tap sits alone in a private aggregate device (`kAudioAggregateDeviceIsPrivateKey`) with no sub-devices. Its IO callback copies each buffer into a single-producer/single-consumer FIFO.
3. **Playback.** A second IO callback runs directly on the real output device. It reads from the FIFO, applies gain and the limiter, and writes to the device.
4. **Device changes.** Changing output (for example, plugging in earbuds) rebuilds the tap for the new device and loads that device's booster setting.

### Why the tap has its own aggregate device

Apple's examples put the tap and the output device in the same aggregate, so one IO callback reads and writes. With Bluetooth, this setup was measured at **~197 ms** of added delay.

Timing a click sent to the device shows why. In a combined aggregate, Core Audio aligns the tap with the output's *playback* time, so the tap only delivers audio once the device would have played it. That's the device's whole latency, 183 ms on the tested earbuds. The audio then goes back through the same 183 ms on its way out, so you hear the Bluetooth delay twice.

In a tap-only aggregate, the same click reached the tap **0 ms** after it was sent. Only buffering is left:

| Setup (OnePlus Buds 4, 44.1 kHz) | Click → tap | Click → Amplify's output |
|---|---|---|
| Tap + output in one aggregate, 512-frame buffer | 185 ms | 208 ms |
| Same, 256-frame buffer | 185 ms | 197 ms |
| **Tap-only aggregate + direct output (current)** | **0 ms** | **15–16 ms** |

Video players already correct for the device's own Bluetooth delay, so lip sync stays right with the booster on.

### FIFO and clock handling

- Both IO callbacks ask for 128-frame buffers. Each device clamps that to its own range: Bluetooth allows 256 at minimum, built-in speakers allow 128.
- The output side keeps a small target queue (tap buffer + half the output buffer + 64 frames) and outputs silence until that much has arrived.
- If the queue runs dry, the target grows by 128 frames (up to 4,096) instead of repeatedly crackling. If the queue gets too long, playback jumps ahead to the target so delay can't build up.
- The tap and the output run on the same device clock, so no resampling (drift compensation) is needed. Turning it off removes another buffer.
- The write counter uses aligned word stores plus memory barriers, so it works back to macOS 14. Swift's `Atomic` needs macOS 15.

### Signal processing

All processing happens in 32-bit float inside the output callback. It never allocates memory, takes locks or calls Objective-C.

| Stage | What it does |
|---|---|
| Gain smoothing | One-pole ramp (~15 ms), so toggling the booster or changing strength never clicks |
| Look-ahead limiter | Stereo-linked, so left and right are turned down together and the stereo image doesn't shift. Sees each sample **1.5 ms** before it plays. **Peak hold** over the look-ahead window keeps the gain down for the whole length of a peak. 0.3 ms attack (5 time constants inside the look-ahead), 200 ms release, threshold 0.89 (≈ −1 dBFS) |
| Soft clip | Leaves everything below 0.97 untouched. Above that, a `tanh` curve stops anything the limiter misses from ever hard-clipping |

Offline test at 3× gain, with a −12 dBFS tone and 0 dBFS drum hits: **peak output 0.891, no clipping, +7.5 dB louder**.

Why it doesn't sound harsh: harshness from a booster is clipping, where waveform tops are cut flat and add buzzy harmonics. The limiter lowers the gain *before* a peak arrives, so tops are never cut. Quiet and medium passages get the full boost. Only the loudest moments are turned down slightly.

### Volume and devices

- The slider controls the device's own hardware volume (`kAudioHardwareServiceDeviceProperty_VirtualMainVolume`, or per-channel volume as a fallback). Changes from the keyboard volume keys or Control Center show up live.
- Booster on/off is saved per device **UID**, so settings survive reconnects and reboots.
- Aggregate and virtual devices (BlackHole, Soundflower, meeting-app drivers) are hidden from the output list.

### Interface

- An `NSPanel` holding an `NSGlassEffectView` on macOS 26, or an `NSVisualEffectView` (`.popover` material) on earlier versions, with SwiftUI inside.
- The window-server shadow draws a square outline on rounded panels, so Amplify draws its own rounded shadow.
- The panel resizes to fit its content. The settings section folds open and closed in place while the top edge stays fixed under the menu bar icon.

### Performance

Measured on an Apple M1 Pro running macOS 27.2:

| | Value |
|---|---|
| CPU, booster off | 0% (nothing is tapped or processed) |
| CPU, booster on | 0.2–0.6% of one core |
| Memory (physical footprint, as shown in Activity Monitor) | 29 MB |
| Download | 275 KB (universal) |

## Build from source

Needs the Xcode Command Line Tools (Swift 6) with the macOS 26 SDK or newer. `build.sh` produces a universal binary that runs on macOS 14.2+.

```bash
./build.sh
open build/Amplify.app
```

| File | Contents |
|---|---|
| `Sources/AudioEngine.swift` | Tap, aggregate device, FIFO, IO callbacks, limiter |
| `Sources/AudioController.swift` | App state: per-device booster, strength, volume, device changes |
| `Sources/Devices.swift` | Output device list, volume control, switching the default output |
| `Sources/PanelView.swift` | SwiftUI panel |
| `Sources/AmplifyApp.swift` | Menu bar item, glass panel window, shadow, resize animation |

## License

MIT
