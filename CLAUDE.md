# CLAUDE.md

Context for AI agents working in this repository.

## Goal

Turn an old Android tablet into an always-on, open source Claude Code token usage dashboard. The project is built in public as a "build to learn" project: every step is documented in a publishable way (LinkedIn posts, open source code).

## Hardware

- Tablet: **HP 7 1800** (2013). Not the HP Slate 7 2800/4600: those are ARM, this one is x86.
- CPU: Intel Atom Z2460 (Medfield, x86, 1 core with Hyper-Threading)
- RAM: 1 GB
- Screen: 7", 1024x600
- Android: 4.1 Jelly Bean (shipped with 4.1.2 according to reports; exact version after factory reset still unconfirmed)
- Browser: old WebKit, not Chromium (Chromium WebView only arrived in Android 4.4). Chrome for Android dropped 4.1 around 2019.

## Architecture

- `broker/`: Node.js + TypeScript process on the Mac. Reads Claude Code usage from `~/.claude/projects/**/*.jsonl` (same source as ccusage) and serves data plus the dashboard over the home Wi-Fi.
- `dashboard/`: lightweight HTML page opened on the tablet in a kiosk browser.
- `docs/`: build logs, one Markdown file per step (`NN-short-name.md`). Images go in `docs/images/`.

## Decisions (do not change without asking)

- **Wi-Fi LAN, not `adb reverse`**: `adb reverse` requires Android 5+.
- **Dashboard must stay light**: ES5 JavaScript (transpile if written in TS), no modern CSS features, data refreshed by simple polling. No heavy frameworks running on the tablet.
- **Apps go to the tablet via `adb install` (APK)**: the Play Store may not work on Android 4.1 anymore.
- **Keep stock Android, root it and strip it down**: no custom ROM exists for this device, and touching the Intel IFWI firmware can brick it.
- **Root method candidate**: TwerkMyMoto (by jcase, made for the Motorola Razr i, same Atom Z2460 CPU) via adb. Only reported working on Android 4.1.2.
- Prefer `pm disable` over uninstalling system apps, so every change is reversible.

## Conventions

- **Code in English**: all identifiers (variables, functions, types, files) are in English. Comments and docs may be in Portuguese.
- **Commits**: English, following [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`...).
- **Never** add `Co-Authored-By` trailers, "Generated with Claude Code" lines or session links to commit messages or PR descriptions.
- **Ask Douglas before changing code.**
- **Keep the README "Getting started" section current**: this is an open source project, and anyone must be able to set up and run their own instance, independent of Douglas's. Every change that adds or changes a feature, a step, a dependency, a setting or a command must update the README "Getting started" section in the same change (prerequisites, hardware, configuration, running the broker, opening the dashboard on the device). Replace the "to be documented" placeholders with real instructions as the code lands, and never document ports, commands or versions that don't exist yet. The panel is local network only; remote access (for example, Tailscale) stays optional and out of scope unless Douglas says otherwise.
- **Documentation is a build log**: each step in `docs/` explains why, what was researched, what failed, and leaves placeholders for real results (📸 for photos/screenshots, ✍️ for values to fill in). Write so it can be published as is.
- README is in English. Build logs may be in Portuguese.
