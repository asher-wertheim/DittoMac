# CLAUDE.md

Project brief for Claude Code sessions on this repository. Read this first.

## What this is

DittoMac is a clipboard manager for macOS, inspired by Ditto for Windows. It lives in the menu bar, saves everything you copy and pastes any past item. Owner: Asher Wertheim. The repository is public as a portfolio project, so code, docs and commit history must stay clean, professional and consistent.

- Swift Package (`Package.swift`), Swift 5.10, macOS 13 or later. AppKit and SwiftUI, GRDB (SQLite), Network framework (Bonjour), CryptoKit.
- Release notes: `CHANGELOG.md`. Add an entry for every user-facing change, and bump `CFBundleShortVersionString` in `Resources/Info.plist`.
- `.github/workflows/build.yml` builds the DMG on every push. A `v*` tag publishes a GitHub Release.

## Working here

- Swift for macOS does not build on Linux. CI builds the app. Test each build on a Mac before a release.
- `./Scripts/build_app.sh` builds `build/DittoMac.app`. `./Scripts/build_dmg.sh` builds the DMG.
- New work goes on a branch and into a PR. Nothing reaches `main` without Asher's OK.

## Rules

- Privacy first: no cloud, no account, no tracking, no network calls except the optional LAN sync between the user's own Macs.
- DittoMac is independent from Ditto. Share no code with it and keep the "not affiliated" note in the README.
- Writing (README, docs, commits): plain short sentences, no em dashes, no curly quotes, no marketing words.
- Never commit personal details: user names, private paths or private email addresses. Screenshots must not show real clipboard content.
- Commit as Asher with his GitHub no-reply email: `256417061+asher-wertheim@users.noreply.github.com`.
