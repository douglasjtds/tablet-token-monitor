# tablet-token-monitor

An open source, always-on Claude Code token usage dashboard running on a repurposed old Android tablet. Built in public, with build logs for every step.

## Why

I use Claude Code every day and wanted to see my token usage at a glance, without opening a terminal or a browser tab. I also had an old HP 7 1800 tablet (2013, 1 GB RAM) sitting in a drawer. This project turns that tablet into a small, always-on panel under my monitor.

It is also a "build to learn" project: every step, including what failed, is documented in [`docs/`](docs/) as a build log.

## Status

Early stage. The repository structure is in place and the first build log (rooting and cleaning up the tablet) is written. No code yet.

## Planned architecture

```
┌──────────────────────────── Mac ─────────────────────────────┐
│  ~/.claude/projects/**/*.jsonl  ──►  broker (Node/TS)        │
│                                       reads usage, serves    │
│                                       JSON + a light page    │
└───────────────────────────────┬──────────────────────────────┘
                                │  home Wi-Fi (LAN)
┌───────────────────────────────▼──────────────────────────────┐
│  HP 7 1800 tablet (Android 4.1, 1024x600)                    │
│  old browser in kiosk mode  ──►  dashboard (plain HTML/ES5)  │
└──────────────────────────────────────────────────────────────┘
```

- **[`broker/`](broker/)**: a small Node.js + TypeScript process on the Mac that reads Claude Code usage from the local JSONL session files (the same source [ccusage](https://github.com/ryoppippi/ccusage) uses) and serves it over the local network.
- **[`dashboard/`](dashboard/)**: a lightweight HTML page built for the tablet's old WebKit browser (ES5 JavaScript, simple CSS, polling).
- **[`docs/`](docs/)**: build logs, one per step.

### Key decisions

- **Wi-Fi LAN instead of `adb reverse`**: `adb reverse` needs Android 5+, and the tablet runs Android 4.1.
- **Lightweight HTML dashboard**: the tablet's browser is old WebKit (Chromium only arrived in Android 4.4), so no modern frameworks on the device.
- **Apps installed via `adb install`**: the Play Store may no longer work on Android 4.1.
- **Keep the stock Android, root it and strip it down**: there is no custom ROM for this x86 (Intel Atom Z2460) tablet.

## Getting started

> **Work in progress.** There is no code yet, so the steps below are a skeleton. This section is updated with every new step, so that anyone can run their own instance, fully independent of mine.

The panel runs only on your local network: a broker on your computer reads your own Claude Code usage, and any device with a browser on the same Wi-Fi opens the dashboard. Nothing is exposed to the internet.

### Prerequisites

- A computer where you use Claude Code. The broker reads the local session files in `~/.claude/projects/`.
- Node.js on that computer (minimum version to be defined with the first broker code).
- Your computer and the display device on the same Wi-Fi network.

### Hardware

Any device with a web browser works as the display: an old Android tablet like the one in this repository, an old phone, or the phone you use today.

A USB cable and `adb` are only needed for the initial setup of an old Android device (for example, rooting it, cleaning it up and installing a kiosk browser, as described in the [build logs](docs/)). Day to day, the device only needs Wi-Fi.

### Configuration

_To be documented once the broker exists._ This will list every setting you need to adjust for your own setup, such as the port the broker listens on.

### Running the broker on your computer

_To be documented once the broker exists._

### Opening the dashboard on the device

1. Find your computer's local IP address on the Wi-Fi network.
2. On the device, open `http://<computer-ip>:<port>` in the browser, where `<port>` is the port the broker listens on (to be defined).
3. Optionally, keep the page full screen with a kiosk browser (details will come in the build logs).

### Remote access (out of scope for now)

The panel is meant for the local network only. Reaching it from outside your network (for example, with Tailscale) is optional and not covered yet.

## Hardware

| Item | Value |
| --- | --- |
| Model | HP 7 1800 (2013) |
| CPU | Intel Atom Z2460 (x86) |
| RAM | 1 GB |
| Screen | 7", 1024x600 |
| Android | 4.1 Jelly Bean (exact version to be confirmed after factory reset) |

## Build logs

| # | Log | Status |
| --- | --- | --- |
| 01 | [Root e limpeza do HP 7 1800](docs/01-root-and-cleanup.md) (Portuguese) | Research done, steps not executed yet |

## Prior art

- [ccusage](https://github.com/ryoppippi/ccusage): CLI that reads Claude Code usage from local JSONL files.
- Clawdmeter and Token Monitor: ESP32-based hardware token monitors.

## License

[MIT](LICENSE)
