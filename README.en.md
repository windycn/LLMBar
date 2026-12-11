# LLMBar · AI Quotas and Token Usage in the Mac Menu Bar

Before starting a long task, glance at your remaining Codex quota, Antigravity reset time, or today’s WorkBuddy and Doubao credit spending. Afterward, follow your token usage through the day. The **Honors System** turns those records into badges, titles, and monthly and annual recaps.

**[Download LLMBar](https://github.com/windycn/LLMBar/releases)** · **[User guide (Chinese PDF)](docs/LLMBar-User-Guide-zh-CN.pdf)** · [Release notes](CHANGELOG.md) · [简体中文](README.md)

<img src="media/dashboard.png" alt="Light and dark Liquid Glass dashboards showing quotas and reset times" width="880">

## At a glance

- **Check quotas.** Pin the accounts you use most, hover for details, and check [weekly quota forecasts](#hover-over-a-seven-day-quota-bar) for Codex and Antigravity.
- **Explore token usage.** Break it down by app, model, and date, or watch live output speed.
- **Manage accounts and alerts.** Switch supported client accounts, configure macOS or Bark notifications, and mute them for six hours from the dashboard.

Supported apps include **OpenAI Codex, Google Antigravity, Tencent WorkBuddy, Doubao, and Doubao Work**. Available quotas and usage details vary by app.

### Hover over a seven-day quota bar

On the dashboard, hover over the colored bar in a **Codex or Antigravity seven-day quota** row. The tooltip uses your current cycle’s consumption rate to estimate when the quota might run out or whether it should last until reset. When enough recent history is available, it also gives a **14-day trend** estimate for comparison. WorkBuddy and Doubao credit bars show balance progress.

## Honors System

<table>
<tr>
<td width="50%" valign="top"><strong>Honors Gallery</strong><br>Collect badges, equip titles, and choose what goes on the main stage.</td>
<td width="50%" valign="top"><strong>Monthly and annual recaps</strong><br>Revisit active days, usage peaks, and favorite apps. Save the annual recap as a GIF or an MP4 with music.</td>
</tr>
<tr>
<td valign="top"><img src="media/gallery.png" width="430" alt="Unlocked Honors Gallery with DeepSeek on the main stage"></td>
<td valign="top"><img src="media/recap.gif" width="430" alt="Animated preview of monthly and annual recap chapters"></td>
</tr>
</table>

### Share a badge

The DeepSeek badge shows a whale on the front and an inscription on the back. When exporting, you can change the name and title or hide the date.

<img src="media/deepseek-share.png" width="500" alt="DeepSeek badge share card with the front and engraved reverse">

*The screenshots and animation use demo data.*

## Download and install

Requires **Apple silicon and macOS 15 or later**. The first installer will appear under **Assets** on [GitHub Releases](https://github.com/windycn/LLMBar/releases) once published. Open the `LLMBar-…-arm64.pkg` installer, launch LLMBar from Applications, then click **+** in the menu bar panel to add an account. Before upgrading, quit LLMBar and close the Honors Gallery.

Once the stable channel is live, LLMBar checks for new versions automatically. Choose Install when prompted to download, verify, and apply the update. Automatic checks can be adjusted under **Settings → Software Update**. The [Chinese user guide](docs/LLMBar-User-Guide-zh-CN.pdf) is also available offline from Settings.

## Data and support

Usage analytics, Honors progress, and share exports are processed on the Mac. Sign-in, quota checks, WorkBuddy check-ins, and optional push notifications contact their respective services.

For support, export and review a redacted diagnostic log from **Settings → Software Update**. Include the build, macOS version, and steps to reproduce in [Issues](https://github.com/windycn/LLMBar/issues). This repository hosts installers, documentation, and release notes.
