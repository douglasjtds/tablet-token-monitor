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
