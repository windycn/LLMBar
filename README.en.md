# LLMBar · AI Quota and Token Usage in the Mac Menu Bar

A macOS menu bar app for checking quotas, credits, and usage across Codex, Antigravity, WorkBuddy, Doubao, and Doubao Work.

**[Downloads](https://github.com/windycn/LLMBar/releases)** · [User Guide (中文 PDF)](docs/LLMBar-User-Guide-zh-CN.pdf) · [Release history (中文)](CHANGELOG.md) · [简体中文](README.md)

<p>
  <img src="media/dashboard.png" alt="LLMBar dashboard showing Codex and Antigravity quotas" width="275">
  <img src="media/gallery.png" alt="An unlocked Honors Gallery with the DeepSeek badge on display" width="505">
</p>

## Download and install

The first installer is being prepared and will appear on the Releases page once published.

LLMBar requires **a Mac with Apple silicon running macOS 15 or later**. Open [Releases](https://github.com/windycn/LLMBar/releases) and select the `LLMBar-…-arm64.pkg` installer under **Assets**. The same page provides the Chinese user guide and SHA-256 checksums.

1. When upgrading, quit LLMBar from the dashboard and close the Honors Gallery.
2. Open the installer to install LLMBar in Applications.
3. Launch LLMBar, click its menu bar item, and use **+** to add an account.

The Chinese user guide is also available at the bottom of Settings.

## Features

- Pin accounts to the menu bar and check remaining quota, reset times, and credit usage. Hover over eligible Codex and Antigravity 7-day quotas for an estimate of when they might run out.
- Explore token usage and output speed by app, model, and date. Check local usage folders in Settings.
- Manage multiple accounts and switch supported client logins. Use macOS notifications or Bark, with a six-hour mute available from the dashboard.
- Collect badges and titles, browse monthly and annual recaps, and export the annual recap locally as a GIF or an MP4 with music.
- Keep the Mac awake with the lid closed, prevent display idle sleep, or dim the built-in screen. Click the brightness control again to restore the previous level.

## Honors Gallery and DeepSeek badge

The preview shows an unlocked collection and a two-sided share card for DeepSeek, including the inscription on the back.

<img src="media/deepseek-share.png" alt="DeepSeek badge share card with front and engraved reverse" width="460">

## Monthly and annual recaps

<img src="media/recap.gif" alt="A slideshow of the monthly and annual recap screens" width="680">

Screenshots use demo data.

## Privacy and support

Usage analytics, award progress, and share exports are processed on the Mac. Sign-in, quota checks, WorkBuddy check-ins, and optional push notifications contact their respective services. Keep account exports and Bark device keys private.

For troubleshooting, export a redacted diagnostic log under **Settings → Software Update**. Review it before sharing, then report the app build, macOS version, and steps to reproduce in [Issues](https://github.com/windycn/LLMBar/issues).

This repository hosts installers, documentation, and release notes.
